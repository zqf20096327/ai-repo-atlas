# VoxHash/ForexSmartBot

⭐ 24 · Python · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/VoxHash/ForexSmartBot) · 组织维护

**面向交易者的多市场桌面交易台：外汇、加密现货与 DEX 交易**

基于 PyQt6 的桌面交易平台，接入外汇、Binance/Kraken 现货与 1inch DEX 交易，默认以模拟盘运行，实盘需通过环境变量与专用密钥双重开启。内置 17+ 策略（其中 7 个基于 ML）、Kelly 公式与回撤风控、并行回测、可视化策略构建器与策略市场。支持 CUDA 加速 ML 训练与推理，可选 Rust 扩展降低指标计算内存。GPL-3.0-or-later 许可，README 声明仅供教育与合法商业用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `dual` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 17+ 内置策略，含 7 个 ML 策略
- 模拟盘/沙盒默认，实盘需 FSB_LIVE_TRADING=1 与专用密钥双重开启
- Kelly 公式与回撤保护的风险控制
- 可选 CUDA 加速与 Rust 指标扩展（fsb_core）

## 适用场景

- 在桌面端同时监控外汇与加密现货组合盈亏
- 用模拟盘先行验证交易策略后再开启实盘
- 通过回测与并行处理测试自定义策略

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L8: > ForexSmartBot — multi-venue desktop trading desk for forex, spot crypto (Binance / Kraken), and DEX swaps (1inch),
> L18: - **Multi-Strategy Trading**: 17+ built-in strategies including 7 ML-based approaches
> L23: - **GPU Acceleration**: CUDA support for 5-20x faster ML training and inference

## 星数曲线

```mermaid
xychart-beta
    title "VoxHash/ForexSmartBot 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 23 --> 25
    line [24, 24]
```

2026-11-27 24 → 2026-12-26 24（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `71e1dc68352d` · [字段定义](../../DATASET.md)*
