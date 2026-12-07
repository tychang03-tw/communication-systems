# 數位通訊

[← 回到總覽](../README.md)

數位調變（ASK / FSK / PSK / QAM）、Matched filter、BER / SER 理論與模擬比較、PSD、眼圖與 FIR / IIR 濾波器設計。

## MAP 決策區域

QPSK 在 AWGN 下、四個符號事前機率不相等時，依 MAP rule 計算平面上每一點的判決結果。

程式：[`QPSK_decision_region.m`](QPSK_decision_region.m)

<p align="center">
  <img src="figures/QPSK_decision_region.jpg" width="550" alt="QPSK MAP 決策區域">
  <br>
  機率大的符號（上方，13/24）決策區域變大，機率小的符號（左方，1/24）區域被壓縮
</p>

## 眼圖

NRZ 訊號通過不同頻寬 W 的理想低通通道，重疊 100 組隨機序列觀察 ISI。

程式：[`eye_pattern.m`](eye_pattern.m)

<p align="center">
  <img src="figures/eye_pattern.jpg" width="550" alt="不同通道頻寬下的眼圖">
  <br>
  通道頻寬 W 越小，ISI 越嚴重、眼圖越閉合；W 夠大時接近理想方波
</p>

## 功率頻譜密度

16-QAM 用 periodogram 估計 PSD，多次平均後與理論 sinc² 頻譜比較，並比較不同 symbol 時間 T。

程式：[`QAM_16_psd_Sf.m`](QAM_16_psd_Sf.m)

<p align="center">
  <img src="figures/QAM16_PSD.jpg" width="550" alt="16-QAM 功率頻譜密度">
  <br>
  200 次平均後與理論頻譜吻合，主瓣位於 ±f<sub>c</sub> = ±3 MHz；T 從 1 μs 拉長到 4 μs，主瓣寬度（2/T）跟著變窄
</p>

## 完整檔案列表（15 個檔案）

| 檔案 | 說明 |
|---|---|
| [`ASKFSK_wave.m`](ASKFSK_wave.m) | ASK、FSK 的 bit stream 與調變波形 |
| [`QAM_8_wave.m`](QAM_8_wave.m) | 8-QAM 調變波形 |
| [`ASK_error.m`](ASK_error.m) | ASK 經 matched filter 解調，在 bit 結束處取樣判決；比較兩種 T<sub>b</sub> 下的模擬 BER 與理論 Q 函數 |
| [`FSK_error.m`](FSK_error.m) | FSK 經 matched filter 解調；比較兩種 T<sub>b</sub> 下的模擬 BER 與理論 Q 函數 |
| [`integrate_dump_receiver.m`](integrate_dump_receiver.m) | Integrate and dump receiver，用 10<sup>5</sup> 個 bit 模擬 antipodal 訊號，觀察 BER 隨 N<sub>0</sub>、振幅、T<sub>b</sub> 的變化 |
| [`QPSK_error.m`](QPSK_error.m) | QPSK：passband 波形 → correlator 取得 I/Q → 內積判決，SER 與理論比較 |
| [`QAM_16_error.m`](QAM_16_error.m) | 16-QAM：passband 波形 → correlator 取得 I/Q → 最小距離判決，SER 與理論比較 |
| [`MPSK_constellation.m`](MPSK_constellation.m) | 8-PSK 在 AWGN 下的星座圖（改 `M` 可換成其他階數） |
| [`QAM_16_constellation.m`](QAM_16_constellation.m) | 16-QAM 在 AWGN 下的星座圖 |
| [`QPSK_decision_region.m`](QPSK_decision_region.m) | QPSK 的 MAP 決策區域（程式內含等機率與不等機率兩組事前機率，目前畫的是不等機率） |
| [`QAM_16_psd_Rtau.m`](QAM_16_psd_Rtau.m) | 16-QAM PSD：先算自相關再做 FFT，與理論比較 |
| [`QAM_16_psd_Sf.m`](QAM_16_psd_Sf.m) | 16-QAM PSD：periodogram 平均，與理論比較 |
| [`eye_pattern.m`](eye_pattern.m) | 不同通道頻寬下的眼圖 |
| [`DSP_filterdesign_FIR.m`](DSP_filterdesign_FIR.m) | 用 `filterDesigner` 設計的 FIR 濾波器，畫出振幅響應與 group delay，並印出 H(z) |
| [`DSP_filterdesign_IIR.m`](DSP_filterdesign_IIR.m) | 用 `filterDesigner` 設計的 IIR 濾波器，畫出振幅響應與 group delay，並印出 H(z) |
