# transkatgirl/Tapestry-Loom

⭐ 150 · Rust · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/transkatgirl/Tapestry-Loom) · 个人维护

**面向高级用户的 LLM 基座模型交互界面**

一个基于 Rust/egui 的桌面图形界面，用于与 LLM 基座模型（base models）交互，设计灵感来自 mikupad、exoloom 等多个同类项目。通过 OpenAI 兼容接口连接外部推理引擎（推荐 llama.cpp 的 llama-server，也说明 vLLM 所需的额外请求参数），支持 logprobs、token ID、seriation 嵌入等功能；提供 weave 文件迁移工具，并可作为 universal-weave 框架的参考实现。提供 Windows/macOS/Linux 预编译二进制，也可从源码编译（需 Rust 与 C 编译器）。README 声明项目仍在开发中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 通过 OpenAI 兼容客户端连接 llama-server、vLLM 等推理引擎
- 推荐 llama-server 以支持除 prompt logprobs 外的全部功能
- 内置推荐基座模型清单，支持 EmbeddingGemma 2 做嵌入/seriation
- 作为 universal-weave 的参考实现，AGPLv3 许可

## 适用场景

- 用本地推理引擎探索和试用 LLM 基座模型
- 基于 universal-weave 构建应用时参考其实现
- 从其他 Loom 实现迁移 weave 文件到此界面

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: A power user focused interface for LLM base models, inspired by the designs of loom, loomsidian, exoloom, logitloom,
> L99: llama.cpp's llama-server is recommended, as it has been confirmed to work properly with *all* of the features withi
> L121: Most inference providers support OpenAI-compatible clients and should work with minimal configuration.

## 星数曲线

```mermaid
xychart-beta
    title "transkatgirl/Tapestry-Loom 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-24", "2026-12-26", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 91 --> 154
    line [96, 97, 98, 99, 149, 149]
```

2026-12-04 96 → 2027-01-02 149（+53）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `4a2c8e7528e9` · [字段定义](../../DATASET.md)*
