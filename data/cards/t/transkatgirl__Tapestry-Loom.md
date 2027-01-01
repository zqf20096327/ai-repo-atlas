# transkatgirl/Tapestry-Loom

⭐ 149 · Rust · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/transkatgirl/Tapestry-Loom) · 个人维护

**面向 LLM 基座模型的高阶用户界面客户端**

以 Rust 编写的桌面应用，为直接使用 LLM base model（非对话微调模型）的用户提供界面，支持以分支树（weave）形式探索生成文本，并与外部推理引擎通过 OpenAI 兼容接口对接。README 给出 llama.cpp llama-server 的推荐配置、vLLM 所需的额外请求参数，以及各推理提供方的已知兼容性问题；提供 releases 页面的预编译二进制与源码编译两种获取方式，并说明从其他 Loom 实现迁移 weaves 的路径。当前处于开发中阶段。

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

- 为 LLM 基座模型设计的高阶用户界面，支持 weaves 结构的分支探索
- 对接 llama.cpp llama-server / vLLM 等 OpenAI 兼容推理引擎
- 提供从其他 Loom 实现迁移 weaves 的迁移助手
- 预编译二进制发布与 Rust 源码编译两种安装途径

## 适用场景

- 在本地通过界面交互式探索基座模型的多种生成分支
- 搭配 llama-server / vLLM 运行基座模型做文本生成实验
- 将其他 Loom 实现的 weaves 迁移到本工具继续使用
- 作为基于 universal-weave 构建应用的参考实现阅读

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: A power user focused interface for LLM base models, inspired by the designs of loom, loomsidian, exoloom, logitloom,
> L92: llama.cpp's llama-server is recommended, as it has been confirmed to work properly with *all* of the features withi

## 星数曲线

```mermaid
xychart-beta
    title "transkatgirl/Tapestry-Loom 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-24", "2026-12-26", "2026-12-30", "2027-01-01"]
    y-axis "stars" 91 --> 154
    line [96, 97, 98, 99, 149]
```

2026-12-03 96 → 2027-01-01 149（+53）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `6342e9b32e94` · [字段定义](../../DATASET.md)*
