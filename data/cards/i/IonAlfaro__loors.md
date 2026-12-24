# IonAlfaro/loors

⭐ 239 · Rust · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/IonAlfaro/loors) · [官网](https://loors.dev) · 个人维护

**本地优先的 AI agent 与可复用工作流平台（桌面/CLI/自托管）**

本地优先的 AI agent 与工作流平台，提供桌面 Studio、命令行与自托管 Web 面板三种形态。Agent Mode 可读取、编辑和测试项目，带实时 diff、共享浏览器、子 agent、后台命令与四级权限；Workflow Studio 以可视化方式定义带检查与重试上限的工作流，也可用自然语言描述由 Workflow Designer 生成。模型可选用内嵌 llama.cpp 运行本地 GGUF，或接入云端 provider；同一引擎可在终端、CI/CD 或服务器以 cron、webhook、Telegram、email 触发。处于 alpha 阶段，版本间可能有变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- Agent Mode：读写测试项目，带 live diff、子 agent、后台命令与四级权限
- Workflow Studio：可视化工作流，检查不过自动重试，支持自然语言生成
- 内嵌 llama.cpp 运行本地 GGUF（CUDA/Vulkan/Metal/CPU），或接云端 provider
- 同一引擎支持 CLI、CI/CD、HTTP API 与 cron/webhook/Telegram/email 触发

## 适用场景

- 让 agent 自动修复项目中的失败测试直到通过
- 把可复用工作流以一次点击或 CI 中重复运行
- 本地模型下让推理不出机器，兼顾隐私
- 在服务器上以 daemon/webhook 托管触发式工作流

## 场景标签

`工作流自动化` `编码 Agent` `推理引擎` · 领域:效率与自动化

## 证据(README 行号)

> L2:  Local-first AI agents and repeatable workflows.
> L19: - **Your models.** GGUF models on an embedded `llama.cpp` (CUDA, Vulkan, Metal or CPU), or OpenAI, Anthropic, Gemin

## 星数曲线

```mermaid
xychart-beta
    title "IonAlfaro/loors 星数(近 8 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 233 --> 242
    line [238, 237, 236, 235, 234, 240, 241, 239]
```

2026-12-16 238 → 2026-12-24 239（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `e08a5ceb8882` · [字段定义](../../DATASET.md)*
