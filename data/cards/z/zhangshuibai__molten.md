# zhangshuibai/molten

⭐ 30 · Metal · Apache-2.0 · 推送 2026-10-29 · [GitHub](https://github.com/zhangshuibai/molten) · 个人维护 · 中文 README

**Mac 专用 Rust+Metal 推理引擎，本地运行 LFM2.5 编码模型**

针对 LiquidAI LFM2.5-24B-A2B（MLX 4-bit 权重）的单一模型推理引擎，纯 Rust + Metal 实现约 6 MB 单二进制，不依赖 Python/PyTorch/MLX。提供 CLI、交互式聊天与 OpenAI 兼容服务器（流式、reasoning_content、tool_calls）。优化手段包括模型特定算子融合、GPU 常驻解码循环、固定形状内核与 M5 矩阵单元 prefill。README 自述由 AI 编码 agent 在 RSI 循环中写成。限制：仅支持 M5 系列 Mac（macOS 26+、24GB+ 内存）、仅支持一个模型、单序列无批处理。Apache-2.0 许可，模型权重需另行下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制约 6 MB，仅链接 macOS 系统框架，无 Python/PyTorch/MLX 依赖
- 提供 CLI、交互式聊天与 OpenAI 兼容 API 服务器（流式/reasoning/tool_calls）
- README 记载由 AI coding agent 在递归自改进循环中编写（DeepSeek V4.1 Flash + Pi harness）
- 内核融合、GPU 常驻解码循环、固定形状内核等模型特定优化

## 适用场景

- 在 M5 Mac 上本地运行 LFM2.5 编码/推理模型
- 通过 OpenAI 兼容接口接入现有客户端工具链
- 复现或核对 MATH-500/IFEval 基准结果

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: Molten is a native **Rust + Metal** inference engine for
> L18: - **Ready to use.** A CLI, an interactive chat and an OpenAI-compatible server with streaming, reasoning output and

## 星数曲线

```mermaid
xychart-beta
    title "zhangshuibai/molten 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-12-12", "2026-12-22"]
    y-axis "stars" 28 --> 31
    line [29, 30, 30]
```

2026-11-23 29 → 2026-12-22 30（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `d392e7ac4de8` · [字段定义](../../DATASET.md)*
