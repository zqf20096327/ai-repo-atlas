# SharpAI/SwiftLM

⭐ 817 · Swift · MIT · 推送 2026-12-30 · [GitHub](https://github.com/SharpAI/SwiftLM) · 组织维护

**Apple Silicon 原生 Swift LLM 推理服务器，OpenAI 兼容 API**

以 Swift 编写的 MLX 模型推理服务器，暴露 OpenAI 兼容 API，编译为单个二进制，无 Python 运行时依赖。提供 SSD 流式加载专家层（--stream-experts）以在低内存 Mac 上运行超大 MoE 模型、TurboQuant KV 缓存压缩、MTP 投机解码、prompt cache、chunked prefill 与视觉模型路径；README 用大量基准表给出 Mac mini M6/M5 Pro 上各模型的吞吐与内存数据。面向需要在 Mac/iPhone 本地运行大模型的开发者，另有 iOS 应用 SwiftBuddy。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制自包含分发，mlx.metallib 随包附带，无需 Python 运行时
- SSD 流式专家层（--stream-experts）绕过 macOS 虚拟内存交换
- OpenAI 兼容 API 服务器，支持 prompt cache、chunked prefill、MTP 投机解码
- 提供 macOS 与 iOS（SwiftBuddy）演示应用

## 适用场景

- 在 Mac 上本地部署 OpenAI 兼容的 LLM API 服务
- 在 32GB 内存 Apple Silicon 上运行超大 MoE 模型
- 为 iOS 设备做端侧推理集成

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: A blazingly fast, native Swift inference server that serves MLX models with a strict **OpenAI-compatible API**.
> L20: ./SwiftLM --model mlx-community/Qwen2.5-3B-Instruct-4bit --port 5413

## 星数曲线

```mermaid
xychart-beta
    title "SharpAI/SwiftLM 星数(近 18 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 800 --> 818
    line [801, 802, 801, 804, 805, 806, 809, 810, 811, 812, 813, 811, 812, 813, 814, 815, 817, 817]
```

2026-12-02 801 → 2026-12-31 817（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `c1aa8755c259` · [字段定义](../../DATASET.md)*
