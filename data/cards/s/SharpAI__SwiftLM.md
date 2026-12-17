# SharpAI/SwiftLM

⭐ 811 · Swift · MIT · 推送 2026-12-16 · [GitHub](https://github.com/SharpAI/SwiftLM) · 组织维护

**Apple Silicon 上的 MLX LLM 推理服务器，提供 OpenAI 兼容 API**

Swift 编写的原生推理服务器，服务 MLX 模型，暴露严格的 OpenAI 兼容 API。无需 Python 运行时，编译为单个二进制，预构建包内捆绑 mlx.metallib。支持 SSD 流式读取超大型 MoE 专家层（--stream-experts）、KV 缓存压缩（--turbo-kv）、MTP 投机解码、视觉模型加载与分块 prefill。README 用 Mac mini M6 32GB 与 M5 Pro 64GB 的基准表说明各量化模型的吞吐与内存占用，并记录已知 bug 与修复情况。面向 Apple Silicon 用户的本地模型部署。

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

- OpenAI 兼容 API 的原生 Swift 推理服务器，单二进制、无 Python 运行时
- --stream-experts 从 NVMe SSD 流式读取 MoE 专家层以绕过内存交换
- TurboQuant KV 缓存压缩与 MTP 投机解码支持
- 附带 iOS 端 SwiftBuddy 应用与测试引导脚本

## 适用场景

- 在 Mac 上以 OpenAI 兼容 API 本地服务 MLX 模型
- 内存有限的 32GB 机器上运行 20GB+ 量化 MoE 模型
- 通过 SSD 流式在 iPhone/iOS 设备运行大模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: A blazingly fast, native Swift inference server that serves MLX models with a strict **OpenAI-compatible API**.
> L20: ./SwiftLM --model mlx-community/Qwen2.5-3B-Instruct-4bit --port 5413
> L157: 3. **An auto-detected VLM that failed to load exited the server.** `Qwen3.6-35B-A3B-UD-MLX-4bit` ships a `preproce

## 星数曲线

```mermaid
xychart-beta
    title "SharpAI/SwiftLM 星数(近 17 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-25", "2026-11-27", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 800 --> 814
    line [801, 802, 803, 802, 801, 802, 801, 804, 805, 806, 809, 810, 811, 812, 813, 811, 811]
```

2026-11-18 801 → 2026-12-17 811（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `a7166f217868` · [字段定义](../../DATASET.md)*
