# amintikk/kronos-webgpu

⭐ 3 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/amintikk/kronos-webgpu) · [官网](https://kronos.aminox.dev) · 个人维护

**浏览器端 K 线预测 Web 应用：用 Kronos/Chronos 基础模型跑时序预测**

纯浏览器端运行的金融 K 线预测应用，通过 WebGPU（不可用时退回多线程 WebAssembly）加载五个导出为 ONNX 的时序基础模型（Kronos mini/small/base、Chronos-Bolt tiny/small），从 Binance/Bybit/OKX/Coinbase 获取实时行情或读取本地 OHLCV CSV，生成百分位扇形与采样路径预测。内置回测（MAPE、方向准确率等指标）、Canvas 自绘图表、结果导出与中英双语界面。无后端，数据不出本机；需 Node.js 24 构建，权重需另行导出并自托管。README 明示不构成投资建议。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五个 ONNX 权重模型（34MB–429MB）经浏览器缓存，KV cache 优化推理
- WebGPU 优先、多线程 WebAssembly 兜底，全程本地推理无后端
- 内置回测评估：MAPE、skill、方向准确率、区间覆盖率
- 支持温度/top-p/top-k/种子等采样参数与自动重预测

## 适用场景

- 在浏览器中对 BTC/USDT 等行情做 K 线预测实验
- 用滚动回测量化模型预测的实际命中率
- 加载自己的 OHLCV CSV 做时序预测分析

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L5: **Candlestick forecasting with foundation models, running entirely in your browser.**
> L23: - **Five models, one click.** Kronos mini, small and base (MIT), plus Amazon's Chronos-Bolt tiny and small (Apache-

## 星数曲线

```mermaid
xychart-beta
    title "amintikk/kronos-webgpu 星数(近 2 点)"
    x-axis ["2026-12-07", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-07 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `0dad418cb515` · [字段定义](../../DATASET.md)*
