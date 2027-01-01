# IonAlfaro/loors

⭐ 237 · Rust · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/IonAlfaro/loors) · [官网](https://loors.dev) · 个人维护

**本地优先的 AI agent 与可复用工作流平台（桌面/CLI/自托管面板）**

以 Tauri + Rust 构建的本地优先 AI agent 平台，提供桌面 Studio、命令行与自托管 web 面板三种形态。Agent Mode 可读取、编辑并测试项目，带实时 diff、共享浏览器、子 agent、后台命令与四级权限控制；Workflow Studio 用可视化流程配检查与重试上限，可由自然语言生成。模型侧内嵌 llama.cpp 运行本地 GGUF（支持 CUDA/Vulkan/Metal/CPU），也可接云厂商端点。无头模式经 cron/webhook/Telegram/email 触发，Linux/macOS 有沙箱。当前为 alpha 阶段，采用 FSL-1.1-MIT 许可，两年后转 MIT。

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

- Agent Mode：读写测试项目，带实时 diff、子 agent 与四级权限
- Workflow Studio：可视化工作流，支持自然语言生成与失败重试
- 内嵌 llama.cpp 运行 GGUF 模型（CUDA/Vulkan/Metal/CPU）
- 无头运行：CI/CD、cron、webhook、Telegram、email 触发

## 适用场景

- 让 agent 修改项目代码并循环跑测试直到通过
- 在本地运行 GGUF 模型驱动 agent，数据不出机器
- 把工作流接入 CI/CD 或服务器定时触发
- 通过 web 面板自托管管理 agent 任务

## 场景标签

`工作流自动化` `推理引擎` · 领域:效率与自动化

## 证据(README 行号)

> L3:  A desktop studio, a command line and a self-hosted web panel, on your models or a provider's.
> L17: - **Agent Mode.** An agent that reads, edits and tests your project, with a live diff, a shared browser, subagents,
> L19: - **Your models.** GGUF models on an embedded `llama.cpp` (CUDA, Vulkan, Metal or CPU), or OpenAI, Anthropic, Gemin

## 星数曲线

```mermaid
xychart-beta
    title "IonAlfaro/loors 星数(近 12 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 233 --> 242
    line [238, 237, 236, 235, 234, 240, 241, 239, 237, 238, 237, 237]
```

2026-12-16 238 → 2027-01-01 237（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `d1a0ca385b61` · [字段定义](../../DATASET.md)*
