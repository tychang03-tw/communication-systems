# 通訊系統模擬

**下世代行動通訊**、**行動通訊**、**數位通訊**三門課程期間的 MATLAB 模擬練習。下世代行動通訊的說明與模擬結果放在本頁；行動通訊與數位通訊放在各自資料夾的 README。

## 下世代行動通訊（[`NexGenMobileCom/`](NexGenMobileCom/)）

ISI 通道（DFE、Precoding、OFDM）、MIMO（Alamouti、ZF、MMSE、V-BLAST、空間調變）、波束成形（MVDR / MMSE）與 DOA 估計（MUSIC、Root-MUSIC、ESPRIT）。

### ISI 通道

5-tap ISI 通道下，比較逐符號判決、決策回授等化器（DFE）、傳送端 precoding、OFDM（64 個子載波、CP = 16）的 BER。

程式：[`ISI_channel.m`](NexGenMobileCom/ISI_channel.m)（不含 OFDM 的版本：[`precoding.m`](NexGenMobileCom/precoding.m)）

<p align="center">
  <img src="NexGenMobileCom/figures/ISI_channel.jpg" width="550" alt="ISI 通道下各方法的 BER">
  <br>
  不處理 ISI 時 BER 卡在 10<sup>−1</sup> 左右的 error floor；DFE、precoder、OFDM 都能消除 ISI，BER 隨 SNR 正常下降
</p>

### MIMO 分集

比較 SISO、MISO（Tx beamforming）、SIMO（MRC）與 2×2 Alamouti code 在 fading 通道下的 BER。

程式：[`MIMO.m`](NexGenMobileCom/MIMO.m)

<p align="center">
  <img src="NexGenMobileCom/figures/MIMO.jpg" width="550" alt="SISO / MISO / SIMO / Alamouti BER 比較">
  <br>
  多天線的 BER 斜率明顯比 SISO 陡；Alamouti 不需要傳送端已知通道，代價是和 MISO / SIMO 相比約差 3 dB
</p>

### MIMO 偵測

5×8 空間多工下比較 ZF、MMSE、V-BLAST 與 4×8 空間調變（2 bit 選天線 + 3 bit 8PSK）的 BER。

程式：[`Spatial_Mod.m`](NexGenMobileCom/Spatial_Mod.m)

<p align="center">
  <img src="NexGenMobileCom/figures/Spatial_modulation.jpg" width="550" alt="ZF / MMSE / V-BLAST / 空間調變 BER 比較">
  <br>
  ZF 直接反轉通道，會放大雜訊；MMSE 把雜訊也納入考量，所以略優於 ZF。V-BLAST 每次先解出最可靠的一路，再從接收訊號中扣掉，後面幾路受到的干擾越來越少，在中高 SNR 明顯優於前兩者；空間調變一次只啟用一根天線，沒有天線間干擾，表現與 V-BLAST 相近
</p>

### 接收端波束成形

20 根天線的 ULA，1 個目標訊號加 3 個干擾，比較 Delay-and-Sum、MMSE、MVDR 的波束場型，以及不同 SNR 下的 MSE。

程式：[`rx_beamformer_beamPattern.m`](NexGenMobileCom/rx_beamformer_beamPattern.m)

<p align="center">
  <img src="NexGenMobileCom/figures/Beam_pattern.jpg" width="550" alt="Delay-and-Sum / MMSE / MVDR 波束場型">
  <br>
  目標訊號在 0°（藍色直線），3 個干擾在 −45°、−40°、38°（紅色直線）。三種方法對目標方向的增益都是 1；但 MVDR 和 MMSE 會在干擾方向把增益壓到接近 0，Delay-and-Sum 只對準目標方向、不會針對干擾調整，干擾仍會從旁瓣漏進來
</p>

程式：[`rx_beamformer_MSE.m`](NexGenMobileCom/rx_beamformer_MSE.m)

<p align="center">
  <img src="NexGenMobileCom/figures/rx_beamformer_MSE.jpg" width="550" alt="Delay-and-Sum / MMSE / MVDR MSE vs. SNR">
  <br>
  Delay-and-Sum 不壓干擾，高 SNR 時 MSE 停在約 4×10<sup>−3</sup>；MVDR 固定目標方向增益為 1，低 SNR 時雜訊被放大而不如 MMSE，中高 SNR 兩者重疊
</p>

### DOA 估計

用 ULA 估計 4 個訊號源的方向。先看 MUSIC pseudo-spectrum 與 Root-MUSIC 多項式的根，再以同一組資料比較 Standard MUSIC（pseudo-spectrum）、Root-MUSIC（多項式求根）、ESPRIT（rotational invariance）在不同天線數下的 MSE。

程式：[`DOA_standardMUSIC_pseudoSpectrum.m`](NexGenMobileCom/DOA_standardMUSIC_pseudoSpectrum.m)

<p align="center">
  <img src="NexGenMobileCom/figures/Pseudo_Spectrum.jpg" width="550" alt="MUSIC pseudo-spectrum">
  <br>
  10 根天線、SNR = 10 dB，MUSIC pseudo-spectrum 的 4 個峰值落在設定的 −43°、−28°、17°、45°
</p>

程式：[`DOA_rootMUSIC_root.m`](NexGenMobileCom/DOA_rootMUSIC_root.m)

<p align="center">
  <img src="NexGenMobileCom/figures/root.jpg" width="550" alt="Root-MUSIC 多項式的根">
  <br>
  Root-MUSIC 多項式的根（○）與單位圓；打 × 的是最靠近單位圓的 4 個根，由其相位換算 DOA
</p>

程式：[`DOA_compare_MSE.m`](NexGenMobileCom/DOA_compare_MSE.m)

<p align="center">
  <img src="NexGenMobileCom/figures/DOA.jpg" width="550" alt="MUSIC / Root-MUSIC / ESPRIT MSE 比較">
  <br>
  天線數越多 MSE 越低；MUSIC 與 Root-MUSIC 幾乎重疊，ESPRIT 誤差較大但不需要角度掃描、計算量最小
</p>

<details>
<summary>完整檔案列表（17 個檔案）</summary>

| 檔案 | 說明 |
|---|---|
| [`conv_filter_1.m`](NexGenMobileCom/conv_filter_1.m) | 訊號與系統複習：弦波通過理想 LPF 的時域摺積與頻域表示 |
| [`conv_filter_2.m`](NexGenMobileCom/conv_filter_2.m) | 訊號與系統複習：三角脈衝通過理想 LPF |
| [`M_PSK_VectorChannel.m`](NexGenMobileCom/M_PSK_VectorChannel.m) | BPSK / QPSK / 8PSK / 16PSK 的 BER（向量通道，用 `pskmod` + `awgn`） |
| [`M_PSK_WaveformChannel.m`](NexGenMobileCom/M_PSK_WaveformChannel.m) | 同上，改用波形通道（passband 波形 + 手刻 correlator） |
| [`precoding.m`](NexGenMobileCom/precoding.m) | ISI 通道：無等化 / DFE / precoder |
| [`ISI_channel.m`](NexGenMobileCom/ISI_channel.m) | 同上，再加上 OFDM |
| [`MIMO.m`](NexGenMobileCom/MIMO.m) | SISO / MISO / SIMO / Alamouti BER |
| [`Spatial_Mod.m`](NexGenMobileCom/Spatial_Mod.m) | ZF / MMSE / V-BLAST / 空間調變 BER |
| [`rx_beamformer_beamPattern.m`](NexGenMobileCom/rx_beamformer_beamPattern.m) | Delay-and-Sum / MMSE / MVDR 波束場型 |
| [`rx_beamformer_MSE.m`](NexGenMobileCom/rx_beamformer_MSE.m) | Delay-and-Sum / MMSE / MVDR 的 MSE vs. SNR |
| [`DOA_standardMUSIC_pseudoSpectrum.m`](NexGenMobileCom/DOA_standardMUSIC_pseudoSpectrum.m) | MUSIC pseudo-spectrum |
| [`DOA_standardMUSIC_MSE.m`](NexGenMobileCom/DOA_standardMUSIC_MSE.m) | MUSIC 的 MSE vs. SNR（M = 10、15、20） |
| [`DOA_rootMUSIC_root.m`](NexGenMobileCom/DOA_rootMUSIC_root.m) | Root-MUSIC 的根在複數平面上的分布 |
| [`DOA_rootMUSIC_MSE.m`](NexGenMobileCom/DOA_rootMUSIC_MSE.m) | Root-MUSIC 的 MSE vs. SNR（M = 10、15） |
| [`ESPRIT.m`](NexGenMobileCom/ESPRIT.m) | ESPRIT 單次估計 |
| [`ESPRIT_MSE.m`](NexGenMobileCom/ESPRIT_MSE.m) | ESPRIT 的 MSE vs. SNR（M = 10、15） |
| [`DOA_compare_MSE.m`](NexGenMobileCom/DOA_compare_MSE.m) | MUSIC / Root-MUSIC / ESPRIT 用同一組資料比較 MSE vs. SNR（M = 10、15） |

</details>

## 行動通訊（[`MobileCommunication/`](MobileCommunication/)）

Rayleigh / Rician 衰落通道下的 BER，以及用 Ray tracing 估計室內路徑損耗。

→ [詳細說明與完整檔案列表](MobileCommunication/README.md)

## 數位通訊（[`DigitalCommunication/`](DigitalCommunication/)）

數位調變（ASK / FSK / PSK / QAM）、Matched filter、BER / SER 理論與模擬比較、PSD、眼圖與 FIR / IIR 濾波器設計。

→ [詳細說明與完整檔案列表](DigitalCommunication/README.md)

## 環境需求

- **MATLAB**，以及以下 toolbox：
  - Communications Toolbox（`pskmod`、`awgn`、`biterr`、`qfunc`、`bi2de`）
  - Signal Processing Toolbox（`freqz`、`grpdelay`、`findpeaks`、`rectpuls`）
  - Statistics and Machine Learning Toolbox（`raylrnd`、`raylpdf`、`normrnd`）

## 執行方式

- 每個 `.m` 都是可以獨立執行的 script，彼此沒有相依，打開後直接 Run 就會畫出結果圖。
- 有些 Monte Carlo 模擬（DOA MSE、MIMO、波束成形 MSE、16-QAM PSD）迴圈次數比較多，執行需要一點時間。
- 每次模擬的資料、雜訊與通道皆為隨機產生，結果曲線會略有差異；高 SNR 區段的錯誤數較少，曲線尾端可能出現起伏。

## 作者

- 張茲逸｜中興大學 電機工程研究所
