# μT-Kernel 3.0 (TRON) → Zephyr RTOS 移植技術レポート（Renesas EK-RA8P1）

📄 **[English Version (PORTING_REPORT.md)](PORTING_REPORT.md)**

---

## 1. 概要

本レポートは、ルネサス エレクトロニクス製ハイエンド MCU 評価ボード **EK-RA8P1**（Arm Cortex-M85 @ 1.0 GHz / Arm Ethos-U55 NPU / TES D/AVE 2D GPU / 2 MB 内蔵 SRAM）において、もともと **μT-Kernel 3.0（TRON）＋ e² studio / FSP** で構築していたマルチメディア＆エッジ AI プロジェクト群（全 7 プロジェクト）を、**Zephyr RTOS** へ移植した際に直面した技術的課題と、その解決策・ノウハウを体系的にまとめた記録です。

### 移植対象プロジェクト一覧

| プロジェクト | 移植元 (TRON) | 主な利用ペリフェラル・機能 |
| :--- | :--- | :--- |
| [`d2_test`](d2_test/) | `tron_d2_test` | 外部 SDRAM 64MB、GLCDC (1024×600)、TES D/AVE 2D (DRW) |
| [`mipi_csi2`](mipi_csi2/) | `tron_mipi_test_ori` | OV5640 (I2C + GPT12 24MHz XCLK)、MIPI D-PHY / CSI-2、VIN DMA、D/AVE 2D |
| [`yoloface_npu`](yoloface_npu/) | `tron_yolo_face_npu` | MIPI カメラ + Arm Ethos-U55 NPU (YOLO-Fastest 顔検出: 8 ms) + HUD |
| [`yoloface_cpu`](yoloface_cpu/) | `tron_yolo_face_cpu` | MIPI カメラ + Cortex-M85 CPU (TFLM + CMSIS-NN: ~4.3 秒) + HUD |
| [`pdm_mic`](pdm_mic/) | `tron_pdm_d2_test` | オンボード PDM マイク (32kHz 20-bit) + DMAC + D/AVE 2D 波形表示 |
| [`pdm_npu`](pdm_npu/) | `tron_pdm_detect` | PDM マイク + Edge Impulse / CMSIS-DSP + Arm Ethos-U55 NPU (0.25 ms) |
| [`pdm_cpu`](pdm_cpu/) | `tron_pdm_detect_cpu` | PDM マイク + Edge Impulse / CMSIS-DSP + Cortex-M85 CMSIS-NN (1.23 ms) |

> **補足（Cortex-M33 サブコアについて）**  
> RA8P1 は Cortex-M85（CPU0）と Cortex-M33（CPU1）のデュアルコア MCU ですが、本リポジトリの全 7 プロジェクトは **`ek_ra8p1/r7ka8p1kflcac/cm85`** によるシングルコア構成で動作しており、M33 コアは起動していません。

---

## 2. 移植で特に難しかったポイントと解決策（実機デバッグの知見）

アプリケーション層（OS API）の書き換え自体は比較的素直でしたが、**本当に難航したのは「Zephyr とルネサス FSP の低レイヤ初期値差」および「高速バス・キャッシュ・GPU 非同期キューの調停」** でした。

### 2.1 Zephyr 未対応ペリフェラルの「FSP ハイブリッド統合」
* **課題**:  
  Zephyr 標準ツリーには RA8P1 の **MIPI D-PHY / CSI-2、VIN、D/AVE 2D (DRW)、PDM マイク、Arm Ethos-U55 NPU** のネイティブドライバが未収録でした。TRON 版では e² studio の Smart Configurator が自動生成した FSP コードをそのまま呼べたため、Zephyr 側での接着設計が必要になりました。
* **解決策**:
  * ルネサス FSP（v6.4.0 ベース）から必要最小限のドライバ（`r_mipi_phy.c`, `r_mipi_csi.c`, `r_vin.c`, `r_pdm.c`, `r_dmac.c`, `rm_ethosu.c`, `dave2d` 等）を抽出し、`CMakeLists.txt` に直接リンク。
  * **ELC / ICU → NVIC 割り込みベクタの手動配線**: Zephyr の Devicetree が確保している割り込みスロットと衝突しない空きベクタを選定し、`R_ICU->IELSR[irq]` と `BSP_ASSIGN_EVENT_TO_CURRENT_CORE()` でイベントを接続したうえで `IRQ_CONNECT()` / `irq_enable()` により Zephyr 管理下へ統合しました。

| サブシステム | 割り当て IRQ ベクタ | ELC イベント | 役割 |
| :--- | :---: | :--- | :--- |
| Arm Ethos-U55 NPU | `20` | `ELC_EVENT_NPU_IRQ` | NPU コマンドストリーム完了通知 |
| PDM マイク DMA | `32`, `33` | `DMAC1_INT`, `PDM_ERR2` | 1,600 サンプル（50 ms）ごとの転送完了・エラー |
| GLCDC (LCD) | `71` | `GLCDC_LINE_DETECT` | Vblank 同期フリップ（テアリング防止） |
| VIN / MIPI-CSI2 | `73` 〜 `79` | `VIN_*`, `MIPICSI_*` | カメラフレーム受信完了・エラー監視（計 7 本） |

---

### 2.2 クロックツリーとピン駆動能力の「見えない初期値差」（液晶の上下ぶらつき）
* **課題**:  
  PDM 波形ビジュアライザを移植した際、描画コードは TRON 版と同一にもかかわらず、**Zephyr 版だけ液晶画面が定期的に上下へ 1 ライン揺れる（ぶらつく）現象** が発生しました。
* **根本原因（TRON と Zephyr のハードウェアレジスタ比較で判明）**:
  1. **PLL2 の出力周波数が 2 倍違っていた**:
     * TRON（FSP）: `PLL2R = 240 MHz` → `LCDCLK = 120 MHz` → 分周比 6 → **ピクセルクロック 20 MHz**
     * Zephyr（`ek_ra8p1.dtsi`）: `PLL2R = 480 MHz` → `LCDCLK = 240 MHz` → 同じ分周比 6 のままにしたため **40 MHz（SDRAM 帯域消費が 2 倍）** で駆動されていた。
  2. **LCD ピンの Drive Strength（駆動能力）不足**:
     * TRON（`pin_data.c`）は全 LCD 信号線に `IOPORT_CFG_DRIVE_HIGH` を設定していたが、Zephyr の `app.overlay` で `drive-strength` を未指定にしていたため最小駆動能力（`low`）で動作し、VSYNC / CLK / DE の波形鈍りによるエッジジッタが物理的に発生していた。
* **解決策（`app.overlay`）**:
  ```dts
  &pinctrl {
      glcdc_default: glcdc_default {
          group1 {
              psels = < ... >;
              drive-strength = "high"; /* TRON と同一の高駆動能力を指定 */
          };
      };
  };

  &zephyr_lcdif {
      output-clock-divisor = <12>;     /* 240 MHz / 12 = 20 MHz (TRON 完全一致) */
  };
  ```
  この 2 行の修正で、定期的な上下ぶらつきと白画面リスクが完全に解消しました。

---

### 2.3 AXI バスマトリクス調停と SDRAM トリプルバッファリング（黒帯・カクつき解消）
* **課題**:  
  1 GHz Cortex-M85、GLCDC（液晶）、VIN（カメラ DMA）、D/AVE 2D（GPU）、Ethos-U55（NPU）が同時に外付け 64MB SDRAM へアクセスすると、バス競合による GLCDC FIFO アンダーランが発生し、画面上部の黒帯欠けや激しい乱れを引き起こしました。
* **解決策**:
  * RA8P1 の AXI バススレーブ調停レジスタを直接設定し、**GLCDC を固定最優先（Group 3）** に設定：
    ```c
    for (int i = 0; i < 18; i++) {
        R_BUS->BUSS[i].CNT = 0x0013; /* Fixed Priority: Group 3 (GLCDC Priority) */
    }
    ```
  * 外部 SDRAM（`0x68000000`）上に 1024×600 RGB565（1.2 MB）の **トリプルフレームバッファ（計 3.6 MB）** を配置し、GLCDC の Vblank 割り込み同期で切り替えることでテアリング・黒帯を完全ゼロにしました。

---

### 2.4 D/AVE 2D（GPU）の「1 フレーム遅延コマンドキュー」と D-Cache 競合（HUD 瞬間点滅）
* **課題**:  
  YOLO 顔検出の移植時、画面左上の緑枠 HUD パネルが **「一瞬だけ見えてすぐ消える」** 現象に直面しました。
* **根本原因**:  
  TES D/AVE 2D ドライバ（`dave_rbuffer.c`）は内部にダブルバッファ型コマンドキューを持つため、**`d2_endframe()` を呼んだ時点ではまだ現フレームの GPU 転送が開始されていません**。次のフレーム先頭の `d2_startframe()` で初めてカメラ映像の拡大転送（`d2_blitcopy`）がハードウェア実行され、CPU がせっかく SDRAM 上に描いた HUD を後ろから丸ごと塗り潰していました。
* **解決策**:
  * **YOLO 版（GPU＋CPU 混在描画）**: `d2_endframe()` 直後に `d2_startframe()` → `d2_flushframe()` で現フレームの GPU 転送を完全に完了させ、`SCB_CleanInvalidateDCache()` 後に CPU で HUD を描画、最後に `SCB_CleanDCache()` を実行する厳密な同期順序を確立。
  * **PDM 版（フル GPU 描画へ発展）**: 5×7 ビットマップフォント（垂直ランレングス最適化）を含めて **全 UI・波形を D/AVE 2D ディスプレイリストへ完全オフロード** し、CPU から SDRAM への直接書き込みとキャッシュフラッシュ競合そのものをゼロにしました。

---

### 2.5 デュアルコア向け SRAM 分割と NPU メモリ最適化（91 ms → 8 ms）
* **RA8P1 内蔵 SRAM（合計 2 MB）の区分け**:
  * **汎用ユーザー SRAM**: 1,664 KB（`0x22000000` 〜 `0x2219FFFF`）
    * Zephyr 標準定義（`r7ka8p1kflcac.dtsi`）ではデュアルコア前提で **M85 用 `sram0`（1,024 KB）** と **M33 用 `sram1`（640 KB）** に分割。
  * **TCM（密結合メモリ）**: M85 用 256 KB（ITCM 128 KB + DTCM 128 KB）＋ M33 用 128 KB。
* **高速化のポイント**:
  * NPU のテンソルアリーナや入力バッファを外付け SDRAM に配置するとバス待ちで推論が **91 ms** まで低下しました。
  * 未使用の M33 領域を含む **オンチップ高速 SRAM1（`0x22170000`）へ明示配置** することで外部バス競合を排除し、YOLO 顔検出の NPU 推論を **8 ms（約 11 倍高速化）** まで短縮しました。
* **外部 SDRAM の要否**:
  * カメラ取込バッファ（QVGA 320×240 YUV422 = 約 150 KB × 3 面）は最初から内蔵 SRAM 上に置かれています。外部 SDRAM が必要なのは **1024×600 LCD フレームバッファ（1 面 1.2 MB × 3 面）のためだけ** であり、ヘッドレス構成なら SDRAM レスで動作可能です。

---

## 3. ドライバ別の移植状況と難易度比較

「Zephyr 本家のサポート有無」によって、ペリフェラルごとの移植コストは明確に分かれました。

| ペリフェラル | 移植状況 | 実装アプローチ | 難易度 | 技術的ポイント |
| :--- | :---: | :--- | :---: | :--- |
| **MIPI-CSI2 カメラ**<br>(OV5640) | **移植済** | 制御(I2C)＝**Zephyr 標準**<br>映像受信(MIPI+VIN)＝**FSP 移植** | ★★★ | OV5640 制御は `i2c_write_read()` へ素直に移行。MIPI/VIN は割り込み 7 本の手動接続＋GPT12 24MHz XCLK＋AXI 調停が必要。 |
| **PDM マイク**<br>(オンボード) | **移植済** | PDM + DMAC とも **FSP 移植** | ★★☆ | `R_BSP_PinCfg()` でピン直接設定、ELC 経由で DMAC1 駆動。ISR 内での `SCB_InvalidateDCache_by_Addr()` と 20-bit 符号拡張が鍵。 |
| **加速度センサ**<br>(I2C IMU) | **未移植**<br>*(TRON 版のみ)* | **Zephyr 標準 I2C / Sensor API** | ★☆☆ | `&iic1` は `mipi_csi2` で動作確認済み。Zephyr 標準 Sensor ドライバが豊富にあるため、`app.overlay` 数行で最も容易に移植可能。 |

---

## 4. スケジューラ・OS プリミティブの差分（μT-Kernel 3.0 vs Zephyr）

基本モデルがどちらも **「優先度ベース・プリエンプティブ型（数値が小さいほど高優先度）」** だったため、TRON の優先度設計（UI 描画＝10、AI 推論＝11）をそのまま踏襲でき、スケジューラ起因の大きな破綻は起きませんでした。

一方で、実装レベルでは以下の 4 点の差分をケアしています。

| 観点 | μT-Kernel 3.0 (TRON) | Zephyr RTOS | 移植時の対応 |
| :--- | :--- | :--- | :--- |
| **タスク直接起床** | タスク固有の起床カウンタあり (`tk_wup_tsk` / `tk_slp_tsk`) | 固有の起床カウンタなし | バイナリセマフォ `K_SEM_DEFINE(g_ai_kick_sem, 0, 1)` + `k_sem_give/take` へ置換 |
| **起動タイミング** | `usermain()` 内で `tk_cre_tsk()` により順次起動 | `K_THREAD_DEFINE()` は起動直後に全スレッド並列開始 | 初期化完了前のアクセスを防ぐため、AI 側でセマフォ待機・初期ディレイ (`k_msleep`) を挿入 |
| **優先度と譲渡** | 正の整数のみ（全プリエンプティブ） | 負＝協調型 / 0 以上＝プリエンプティブ。タイムスライス既定無効 | 全て 0 以上（10, 11, 14）に配置し、描画ループ末尾に `k_yield()` を明示。PDM ログタスクは UART 待ちジッタ回避のため **優先度 14** へ引き下げ |
| **ビルド・設定** | e² studio (Eclipse / Make) + GUI 自動生成 C コード | `west` + CMake + Ninja + Devicetree (`app.overlay`) + Kconfig (`prj.conf`) | `CONFIG_STD_CPP17=y` で TFLM / Edge Impulse を統一ビルド、CLI 再現性を確立 |

> **スケジューラのオーバーヘッド差について**  
> 本プロジェクトの周期は ms〜秒オーダー（液晶 20 ms、NPU 8 ms、PDM DMA 50 ms）のため、μT-Kernel と Zephyr のコンテキストスイッチ速度差（数 μs 領域）は実測上見えませんでした。数 μs 単位の超厳密なモーター制御等では μT-Kernel の極小・決定論性がより活きる一方、今回のような複合エッジ AI システムでは Zephyr のエコシステムとプリエンプティブ動作で十分なリアルタイム性を達成できました。

---

## 5. 実機ベンチマーク結果（Zephyr RTOS / EK-RA8P1）

| タスク | 実行プロセッサ | 推論時間（実測） | ディスプレイ更新 | NPU による高速化 |
| :--- | :--- | :---: | :---: | :---: |
| **YOLO 顔検出** (`yoloface_npu`) | **Arm Ethos-U55 NPU** (SRAM1) | **~8 ms** | **48 FPS** (Vblank 同期) | **約 537 倍 高速** |
| YOLO 顔検出 (`yoloface_cpu`) | Cortex-M85 CPU (TFLM + CMSIS-NN) | ~4,298 – 4,357 ms | **48 FPS** (Vblank 同期) | 基準 (1.0×) |
| **音声キーワード認識** (`pdm_npu`) | **Arm Ethos-U55 NPU** | **~0.25 ms** (249–252 μs)<br>*(MFCC DSP: 32.5 ms)* | **60 FPS** 波形表示 | **約 4.9 倍 高速** |
| 音声キーワード認識 (`pdm_cpu`) | Cortex-M85 CPU (CMSIS-NN Helium) | ~1.23 ms (1,232–1,235 μs)<br>*(MFCC DSP: 40.8 ms)* | **60 FPS** 波形表示 | 基準 (1.0×) |
| **MIPI カメラ表示** (`mipi_csi2`) | VIN DMA + D/AVE 2D GPU | 0 ms (ゼロコピー) | **48 – 51 FPS** | ハードウェア処理 |

特に `yoloface_cpu` では、**CPU 推論が 1 回あたり約 4.3 秒かかっている間も、高優先度の描画スレッド（優先度 10）が Vblank ごとにプリエンプトすることでカメラ映像は 48 FPS のまま 1 フレームもコマ落ちしない** ことを実証しました。

---

## 6. まとめ

今回の μT-Kernel 3.0 → Zephyr RTOS 移植から得られた最大の知見は次の 3 点です。

1. **RTOS 層（スケジューラ・同期）の移植性は高い**: プリエンプティブ優先度設計はそのまま通用し、セマフォ化・起動順序保証・`k_yield()` の整理で同等のリアルタイム性を維持できた。
2. **最大の壁は「ハードウェア初期値の差分」と「バス／キャッシュ／GPU の調停」**: PLL2 クロック（20 MHz vs 40 MHz）、LCD ピンの Drive Strength、AXI バス優先度、D/AVE 2D の 1 フレーム遅延キュー、Cortex-M85 D-Cache 整合の 5 点を突き止めたことで、実機での完全な安定動作に到達できた。
3. **Zephyr × FSP ハイブリッド構成の有効性**: Zephyr 未対応の最新 MCU ペリフェラルであっても、FSP モジュールの選択的抽出と ICU/ELC 割り込み接続を行うことで、Zephyr のモダンな開発基盤（`west` / Devicetree / Kconfig / C++17）と RA8P1 のフルハードウェア性能（MIPI + D/AVE 2D + Ethos-U55）を両立できる。
