# teros-hq/teros

⭐ 166 · TypeScript · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/teros-hq/teros) · [官网](https://teros.ai) · 组织维护

**开源 AI Agent 操作系统：构建、运行和扩展具备工具能力的智能体**

Teros 是一个以 TypeScript 编写、通过 Docker 自托管的 AI Agent 平台，采用 GNU AGPL v3 许可。其核心概念包括：带人格、记忆与系统提示的 Agent，可多 Agent 在工作区协作并共享任务列表；以及名为 MCA 的工具系统，内置 70 余个应用，覆盖生产力、开发、AI/媒体与业务集成类。每个 Agent 可指定不同的 LLM 提供商，支持本地 Ollama 与任意 OpenAI 兼容端点。安装脚本需 Docker，约 5–10 分钟；开发环境还需 Node 26、pnpm 12 与 C/C++ 工具链。平台每 24 小时发送一次遥测报告，管理员可在设置中关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 70 余个 MCA 工具应用，覆盖 Gmail/GitHub/Slack/Notion 等服务
- 多 Agent 工作区：共享上下文与可被认领的 Tasks 任务列表
- 支持多个 LLM 提供商及任意 OpenAI 兼容端点，每个 Agent 可用不同模型
- 端口冲突自动协商、版本固定与应用内更新机制

## 适用场景

- 自托管一个可持续运行、能调用多种工具的个人 AI 助手
- 让多个 Agent 在共享工作区协作处理项目任务
- 接入本地模型或自有 OpenAI 兼容端点运行 Agent

## 场景标签

`多智能体` `AI 助手` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L35: Teros is a fair source platform for building and running **AI agents with real tool capabilities**. Think of it as 
> L49: The tool system, called **Agent Apps** in the app (MCAs, Model Context Apps, in the code). An MCA is a self-contain
> L55: LLM backends. Teros supports Anthropic, OpenAI, Google Gemini, OpenRouter, Ollama (local and cloud), Zhipu, MiniMax

## 星数曲线

```mermaid
xychart-beta
    title "teros-hq/teros 星数(近 26 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 73 --> 174
    line [81, 87, 93, 103, 104, 106, 110, 120, 125, 126, 129, 132, 134, 136, 143, 145, 149, 151, 154, 156, 158, 159, 160, 165, 166, 166]
```

2026-12-02 81 → 2026-12-31 166（+85）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `974c393f3fb9` · [字段定义](../../DATASET.md)*
