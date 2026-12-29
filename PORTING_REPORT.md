# Porting Technical Report: μT-Kernel 3.0 (TRON) to Zephyr RTOS on Renesas EK-RA8P1

📄 **[日本語版レポート (PORTING_REPORT_ja.md)](PORTING_REPORT_ja.md)**

---

## 1. Overview

This report documents the engineering challenges, root-cause analyses, and architectural solutions obtained while porting seven multimedia and edge AI projects from **μT-Kernel 3.0 (TRON) + e² studio / FSP** to native **Zephyr RTOS** on the **Renesas EK-RA8P1** evaluation kit (Arm Cortex-M85 @ 1.0 GHz, Arm Ethos-U55 microNPU, TES D/AVE 2D GPU, and 2 MB on-chip SRAM).

### Ported Projects

| Zephyr Project | Original (TRON) | Key Peripherals & Capabilities |
| :--- | :--- | :--- |
| [`d2_test`](d2_test/) | `tron_d2_test` | External 64MB SDRAM, GLCDC (1024×600), TES D/AVE 2D (DRW) |
| [`mipi_csi2`](mipi_csi2/) | `tron_mipi_test_ori` | OV5640 (I2C + GPT12 24MHz XCLK), MIPI D-PHY / CSI-2, VIN DMA, D/AVE 2D |
| [`yoloface_npu`](yoloface_npu/) | `tron_yolo_face_npu` | MIPI Camera + Arm Ethos-U55 NPU (YOLO-Fastest Face Detection: 8 ms) + HUD |
| [`yoloface_cpu`](yoloface_cpu/) | `tron_yolo_face_cpu` | MIPI Camera + Cortex-M85 CPU (TFLM + CMSIS-NN: ~4.3 s) + HUD |
| [`pdm_mic`](pdm_mic/) | `tron_pdm_d2_test` | Onboard PDM Microphone (32kHz 20-bit) + DMAC + D/AVE 2D Oscilloscope |
| [`pdm_npu`](pdm_npu/) | `tron_pdm_detect` | PDM Mic + Edge Impulse / CMSIS-DSP + Arm Ethos-U55 NPU (0.25 ms) |
| [`pdm_cpu`](pdm_cpu/) | `tron_pdm_detect_cpu` | PDM Mic + Edge Impulse / CMSIS-DSP + Cortex-M85 CMSIS-NN (1.23 ms) |

> **Note on Cortex-M33 Secondary Core**  
> Although the RA8P1 is a dual-core MCU (Cortex-M85 CPU0 + Cortex-M33 CPU1), all seven projects in this repository run single-core on **`ek_ra8p1/r7ka8p1kflcac/cm85`**, leaving the Cortex-M33 core halted.

---

## 2. Hardest Challenges & Key Technical Solutions

Porting the application-level RTOS APIs was relatively straightforward. The **real engineering hurdles** were hidden low-level default differences between Zephyr and Renesas FSP, along with high-speed AXI bus, cache, and asynchronous GPU synchronization on a 1 GHz Cortex-M85.

### 2.1 Hybrid Integration of Unmerged Peripherals (FSP on Zephyr)
* **Challenge**:  
  Upstream Zephyr did not yet include native drivers for RA8P1's **MIPI D-PHY / CSI-2, VIN, D/AVE 2D (DRW), PDM microphone, or Arm Ethos-U55 NPU**. Whereas the TRON build could directly call e² studio Smart Configurator code, Zephyr required an explicit glue layer.
* **Solution**:
  * Extracted minimal, proven driver modules from Renesas FSP v6.4.0 (`r_mipi_phy.c`, `r_mipi_csi.c`, `r_vin.c`, `r_pdm.c`, `r_dmac.c`, `rm_ethosu.c`, `dave2d`) and compiled them directly via `CMakeLists.txt`.
  * **Manual ELC / ICU → NVIC Interrupt Wiring**: Selected free interrupt vectors that do not collide with Zephyr Devicetree peripherals, routed ELC events via `R_ICU->IELSR[irq]` and `BSP_ASSIGN_EVENT_TO_CURRENT_CORE()`, and registered ISRs through Zephyr's `IRQ_CONNECT()` / `irq_enable()`.

| Subsystem | NVIC Vector(s) | ELC Event(s) | Function |
| :--- | :---: | :--- | :--- |
| Arm Ethos-U55 NPU | `20` | `ELC_EVENT_NPU_IRQ` | NPU command stream completion |
| PDM Microphone DMA | `32`, `33` | `DMAC1_INT`, `PDM_ERR2` | 1,600-sample (50 ms) block completion & error |
| GLCDC (LCD) | `71` | `GLCDC_LINE_DETECT` | Vblank-synchronized framebuffer swap |
| VIN / MIPI-CSI2 | `73` – `79` | `VIN_*`, `MIPICSI_*` | Camera capture & CSI-2 status/error (7 IRQs) |

---

### 2.2 Hidden Clock Tree & Pin Drive Strength Differences (Vertical LCD Wobble)
* **Challenge**:  
  During the PDM visualizer port, the exact same rendering logic that worked smoothly on TRON suffered from a **periodic 1-line vertical wobble/jitter** on Zephyr.
* **Root Cause (found via register-level diff against TRON)**:
  1. **2× Pixel Clock Mismatch from PLL2 Defaults**:
     * TRON (FSP): `PLL2R = 240 MHz` → `LCDCLK = 120 MHz` → divisor 6 → **20 MHz pixel clock**
     * Zephyr (`ek_ra8p1.dtsi`): `PLL2R = 480 MHz` → `LCDCLK = 240 MHz` → using divisor 6 resulted in **40 MHz**, doubling SDRAM bandwidth demand and tightening panel blanking margins.
  2. **Insufficient LCD Pin Drive Strength**:
     * TRON explicitly configured `IOPORT_CFG_DRIVE_HIGH` on all LCD pins, whereas Zephyr's `app.overlay` omitted `drive-strength` and defaulted to `low`, causing signal slewing and VSYNC/DE edge jitter.
* **Fix (`app.overlay`)**:
  ```dts
  &pinctrl {
      glcdc_default: glcdc_default {
          group1 {
              psels = < ... >;
              drive-strength = "high"; /* Match TRON High Drive configuration */
          };
      };
  };

  &zephyr_lcdif {
      output-clock-divisor = <12>;     /* 240 MHz / 12 = 20 MHz (Matches TRON) */
  };
  ```
  These two settings completely eliminated vertical jitter and white-screen occurrences.

---

### 2.3 AXI Bus Matrix Arbitration & SDRAM Triple-Buffering (Eliminating Black Bands)
* **Challenge**:  
  Simultaneous external 64MB SDRAM accesses by the 1 GHz Cortex-M85, GLCDC, VIN DMA, D/AVE 2D, and NPU starved GLCDC reads, producing black horizontal bands and severe flicker.
* **Solution**:
  * Configured RA8P1 AXI Bus Slave Arbitration to **Fixed Priority (Group 3 = GLCDC highest priority)**:
    ```c
    for (int i = 0; i < 18; i++) {
        R_BUS->BUSS[i].CNT = 0x0013; /* Fixed Priority: Group 3 (GLCDC Priority) */
    }
    ```
  * Allocated **triple 1024×600 RGB565 framebuffers (~3.6 MB total)** in external SDRAM (`0x68000000`) synchronized to GLCDC Vblank line interrupts for zero tearing.

---

### 2.4 D/AVE 2D 1-Frame Delayed Command Queue & D-Cache Coherency (HUD Blinking)
* **Challenge**:  
  In `yoloface_npu`, the top-left green HUD panel only flashed briefly instead of remaining permanently visible.
* **Root Cause**:  
  Inside TES D/AVE 2D (`dave_rbuffer.c`), `d2_endframe()` finishes recording commands into a double-buffered display list **without launching the hardware yet**; actual GPU execution starts on the *next* `d2_startframe()`. Consequently, the delayed camera blit overwrote the HUD that the CPU had already drawn into SDRAM.
* **Solution**:
  * **YOLO Vision Apps (GPU + CPU hybrid)**: Explicitly triggered `d2_startframe()` immediately after `d2_endframe()` followed by `d2_flushframe()`, invalidated D-Cache (`SCB_CleanInvalidateDCache()`), drew the HUD via CPU, and cleaned D-Cache (`SCB_CleanDCache()`) before display submission.
  * **PDM Audio Apps (100% GPU rendering)**: Offloaded every UI card, waveform, and 5×7 bitmap glyph (with vertical run-length batching) into the D/AVE 2D display list, eliminating direct CPU writes to SDRAM and all D-Cache contention.

---

### 2.5 Dual-Core SRAM Partitioning & On-Chip SRAM1 NPU Placement (91 ms → 8 ms)
* **RA8P1 On-Chip SRAM Breakdown (2 MB Total)**:
  * **User SRAM**: 1,664 KB (`0x22000000` – `0x2219FFFF`), split by Zephyr's default Devicetree (`r7ka8p1kflcac.dtsi`) into **`sram0` (1,024 KB for Cortex-M85)** and **`sram1` (640 KB for Cortex-M33)**.
  * **TCM**: 256 KB for Cortex-M85 (128 KB ITCM + 128 KB DTCM) + 128 KB for Cortex-M33.
* **Performance Breakthrough**:
  * Placing the NPU Tensor Arena and model input buffer in external SDRAM resulted in **91 ms** latency due to bus contention.
  * Mapping them directly into unused **on-chip SRAM1 (`0x22170000`)** cut YOLO inference latency to **8 ms (~11× speedup)**.
* **SDRAM Necessity**:
  * Camera VIN capture buffers (320×240 YUV422 ≈ 150 KB × 3) already reside in internal SRAM. External SDRAM is only required for the **1024×600 LCD triple framebuffers (1.2 MB × 3)**; headless MIPI + AI deployments need zero external SDRAM.

---

## 3. Peripheral Driver Porting Breakdown

Porting effort correlated directly with upstream Zephyr driver availability:

| Peripheral | Port Status | Strategy | Difficulty | Key Notes |
| :--- | :---: | :--- | :---: | :--- |
| **MIPI-CSI2 Camera**<br>(OV5640) | **Ported** | Control (I2C) = **Zephyr Native**<br>Data (MIPI+VIN) = **FSP Port** | ★★★ | OV5640 I2C migrated cleanly to `i2c_write_read()`. MIPI/VIN required 7 manual IRQs, GPT12 24MHz XCLK, and AXI bus tuning. |
| **PDM Microphone**<br>(Onboard) | **Ported** | PDM + DMAC = **FSP Port** | ★★☆ | Direct pin mux via `R_BSP_PinCfg()`, ELC-triggered DMAC1, `SCB_InvalidateDCache_by_Addr()` in ISR, and 20-bit sign extension. |
| **Accelerometer**<br>(I2C IMU) | **Not Ported**<br>*(TRON only)* | **Zephyr Native I2C / Sensor API** | ★☆☆ | `&iic1` is already verified in `mipi_csi2`; Zephyr provides built-in IMU sensor drivers, requiring only a few lines in `app.overlay`. |

---

## 4. Scheduler & RTOS Primitive Differences (μT-Kernel 3.0 vs. Zephyr)

Because both OSes use **priority-based preemptive scheduling (lower numeric value = higher priority)**, the TRON task architecture (Display = Priority 10, AI Inference = Priority 11) transferred cleanly without scheduling failures. Four subtle differences were addressed:

| Aspect | μT-Kernel 3.0 (TRON) | Zephyr RTOS | Porting Adjustment |
| :--- | :--- | :--- | :--- |
| **Task Wakeup** | Built-in per-task wakeup count (`tk_wup_tsk` / `tk_slp_tsk`) | No per-thread wakeup counter | Replaced with binary semaphore (`K_SEM_DEFINE(g_ai_kick_sem, 0, 1)`) and `display_write()` sync |
| **Startup Order** | Imperative creation in `usermain()` (`tk_cre_tsk`) | `K_THREAD_DEFINE()` starts all threads concurrently at boot | Added semaphore waits / startup delay (`k_msleep`) in AI thread until HW init completes |
| **Priority & Yielding** | Positive priorities (all preemptive) | Negative = Cooperative, `>= 0` = Preemptive; timeslicing off by default | Kept all threads `>= 0`, added explicit `k_yield()` in display loops, lowered PDM logger `Task 2` to **Priority 14** to prevent UART blocking jitter |
| **Toolchain & Config** | e² studio (Eclipse/Make) + generated C configs | `west` + CMake + Ninja + Devicetree (`app.overlay`) + Kconfig (`prj.conf`) | Enabled `CONFIG_STD_CPP17=y` for TFLM / Edge Impulse with reproducible CLI builds |

> **Scheduler Overhead Observation**  
> Because workloads operate on millisecond-to-second timescales (20 ms frame period, 8 ms NPU inference, 50 ms PDM DMA blocks), microsecond-level context-switch differences between μT-Kernel and Zephyr were negligible in practice.

---

## 5. Measured Hardware Benchmarks (Zephyr RTOS on EK-RA8P1)

| Task | Execution Core | Measured Inference Time | Display Rate | NPU Speedup |
| :--- | :--- | :---: | :---: | :---: |
| **YOLO Face Detection** (`yoloface_npu`) | **Arm Ethos-U55 NPU** (SRAM1) | **~8 ms** | **48 FPS** (Vblank sync) | **~537× Faster** |
| YOLO Face Detection (`yoloface_cpu`) | Cortex-M85 CPU (TFLM + CMSIS-NN) | ~4,298 – 4,357 ms | **48 FPS** (Vblank sync) | Baseline (1.0×) |
| **Voice Keyword Spotting** (`pdm_npu`) | **Arm Ethos-U55 NPU** | **~0.25 ms** (249–252 μs)<br>*(MFCC DSP: 32.5 ms)* | **60 FPS** Oscilloscope | **~4.9× Faster** |
| Voice Keyword Spotting (`pdm_cpu`) | Cortex-M85 CPU (CMSIS-NN Helium) | ~1.23 ms (1,232–1,235 μs)<br>*(MFCC DSP: 40.8 ms)* | **60 FPS** Oscilloscope | Baseline (1.0×) |
| **MIPI Camera Stream** (`mipi_csi2`) | VIN DMA + D/AVE 2D GPU | 0 ms (Zero-copy) | **48 – 51 FPS** | Pure Hardware |

Notably, in `yoloface_cpu`, **even while CPU inference takes ~4.3 seconds per frame, the higher-priority display thread (Priority 10) preempts on every Vblank, maintaining a tear-free 48 FPS live preview without dropping a single frame**.

---

## 6. Key Takeaways

1. **High RTOS Portability**: Preemptive priority scheduling maps cleanly from μT-Kernel 3.0 to Zephyr once task wakeups, boot synchronization, and explicit `k_yield()` / logger priorities are handled.
2. **Real Bottlenecks Live at the Silicon Boundary**: Resolving PLL2 pixel clock defaults (20 MHz vs. 40 MHz), LCD pin drive strength, AXI bus priority, D/AVE 2D's 1-frame command queue delay, and Cortex-M85 D-Cache coherency was the key to rock-solid hardware stability.
3. **Practicality of Zephyr + FSP Hybrid Architecture**: Selectively reusing vendor FSP modules wired into Zephyr's ICU/NVIC unlocks bleeding-edge MCU accelerators (MIPI-CSI2, D/AVE 2D, Ethos-U55) today while enjoying Zephyr's modern CLI, Devicetree, and Kconfig ecosystem.
