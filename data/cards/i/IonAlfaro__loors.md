# IonAlfaro/loors

⭐ 237 · Rust · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/IonAlfaro/loors) · [官网](https://loors.dev) · 个人维护

**本地优先的 AI agent 与可复用工作流平台：桌面端+CLI+自托管面板**

提供三种形态：桌面 Studio（Tauri）、命令行与自托管 Web 面板，引擎基于 Rust 并内嵌 llama.cpp。核心功能包括 Agent Mode（读取、编辑、测试项目，带实时 diff、共享浏览器、子代理与四级权限，完成后自动运行项目测试并回滚失败结果）和 Workflow Studio（可视化工作流，支持检查、重试上限与自然语言生成）。支持本地 GGUF 模型或多家云端提供商；无头模式可由 cron、webhook、Telegram 或 email 触发。当前处于 alpha 阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 内嵌 llama.cpp 支持 GGUF 本地模型（CUDA/Vulkan/Metal/CPU 后端）
- Agent Mode 自动运行项目测试并可回滚未通过的工作
- 同一引擎支持终端、CI/CD、服务器无头运行
- Linux/macOS 命令沙箱与四级代理权限控制

## 适用场景

- 让 agent 自动修复失败测试并验证结果
- 本地运行模型处理私有代码，推理不出机器
- 用可视化工作流封装可重复的开发任务并在 CI 中执行

## 场景标签

`编码 Agent` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L17: - **Agent Mode.** An agent that reads, edits and tests your project, with a live diff, a shared browser, subagents,
> L19: - **Your models.** GGUF models on an embedded `llama.cpp` (CUDA, Vulkan, Metal or CPU), or OpenAI, Anthropic, Gemin

## 星数曲线

```mermaid
xychart-beta
    title "IonAlfaro/loors 星数(近 12 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 233 --> 242
    line [238, 237, 236, 235, 234, 240, 241, 239, 237, 238, 237, 237]
```

2026-12-16 238 → 2027-01-02 237（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `71fbdc256bb0` · [字段定义](../../DATASET.md)*
