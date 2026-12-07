# 行動通訊

[← 回到總覽](../README.md)

Rayleigh / Rician 衰落通道下的 BER，以及用 Ray tracing 估計室內路徑損耗。

## 衰落通道下的 BPSK

用三種方式產生 Rayleigh fading（`raylrnd`、二路高斯、circular symmetric complex Gaussian），並調整 LOS 權重模擬 Rician 通道，比較 BER。

程式：[`BpskBer.m`](BpskBer.m)

<p align="center">
  <img src="figures/BPSK_small_scale_fading_channel.jpg" width="550" alt="BPSK 在衰落通道下的 BER">
  <br>
  AWGN 的 BER 隨 SNR 指數下降，Rayleigh fading 下只剩約每 10 dB 降一個數量級，三種 Rayleigh 產生方式結果一致；加入 LOS 成分的 Rician 通道落在兩者之間
</p>

## 射線追蹤

50 m × 50 m 室內環境，用 image method 計算 LOS 加上 1～3 次牆面反射的接收功率，再用線性擬合估計路徑損耗斜率。

程式：[`RayTracing.m`](RayTracing.m)

<p align="center">
  <img src="figures/raytracing.jpg" width="800" alt="射線追蹤：接收功率與路徑損耗斜率">
  <br>
  只有 LOS 時斜率為 −2（自由空間路徑損耗）；加入反射後出現多路徑造成的功率起伏，擬合斜率依序變為 −1.95、−1.83、−1.60
</p>

## 完整檔案列表（3 個檔案）

| 檔案 | 說明 |
|---|---|
| [`Rayleigh_Rician_pdf.m`](Rayleigh_Rician_pdf.m) | 由二路高斯隨機變數產生 envelope，比較 Rayleigh / Rician 的模擬 histogram 與理論 PDF |
| [`BpskBer.m`](BpskBer.m) | BPSK 在 AWGN、Rayleigh（三種寫法）、Rician 下的 BER |
| [`RayTracing.m`](RayTracing.m) | 室內射線追蹤，LOS + 1～3 次反射，估計路徑損耗斜率 |
