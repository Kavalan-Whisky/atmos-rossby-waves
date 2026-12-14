# 大氣 Rossby 波與阻塞 · Rossby Waves & Blocking

β 平面通道上的正壓渦度方程即時求解：半拉格朗日平流絕對渦度 q=ζ+βy，
流函數以 x 向 FFT + y 向三對角法反演 Poisson 方程 ∇²ψ=ζ（南北牆 ψ=0、東西週期）。

## 功能
- 點按放入氣旋/反氣旋渦度異常（Shift 反號），振幅與半徑可調
- 預設：阻塞偶極子、波列、單一氣旋/反氣旋、隨機擾動
- β、背景西風 U、線性阻尼即時調整
- 診斷：擾動動能、渦度擬能、平均絕對渦度、靜止波數 Ks=√(β/U)
- Rossby 色散關係相速/群速對照顯示

## 免責聲明
非營利教育用途之教學模型，無因次理想化模擬（示意），不構成天氣預報。
Educational, non-commercial; schematic teaching model only. MIT-style use for learning.
