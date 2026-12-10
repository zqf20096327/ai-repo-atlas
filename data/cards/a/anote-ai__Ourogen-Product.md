# anote-ai/Ourogen-Product

⭐ 36 · Python · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/anote-ai/Ourogen-Product) · [官网](https://chat.anote.ai/) · 组织维护

**面向开发者与企业的多智能体 AI 助手 monorepo**

Ourogen 是一个 monorepo，包含 Web 聊天应用、Flask 后端、代码 CLI、VS Code 扩展、Electron 桌面应用、移动端与 SDK 等多个包，提供聊天、文档问答和编程辅助。核心机制为多智能体协作：Orchestrator 负责任务分配与监控，Agent、Task、Crew、Workflows 组织协作策略，Models（GPT、Claude、Mistral、Gemini、Llama）与 Tools（搜索、数据提取、文件上传等）支撑执行，内置 Registry 提供编码、RFP、外联等场景 Agent。本地启动依赖 Docker Compose，并提供 npm 发布的 CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多智能体框架：Orchestrator/Agent/Task/Crew/Workflows 协作机制
- 多包形态：Web、CLI、VS Code 扩展、Electron 桌面、移动端与 TS/Python SDK
- Agent Registry 内置 AI 编码、RFP、外联、求职等领域 Agent
- 支持 GPT、Claude、Mistral、Gemini、Llama 等模型接入

## 适用场景

- 搭建多智能体协作系统并管理任务分配
- 用 AI 辅助完成编码、PR 与功能实现
- 自动化邮件外联与线索生成流程
- 通过聊天与文档问答获取 AI 回答

## 场景标签

`多智能体` `AI 助手` `文档问答` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: Ourogen is an AI assistant for chat, questions about your documents, and coding help. This
> L34: |**Orchestrator**|Central hub for task assignment, execution, and monitoring. Manages agent interactions and refine

## 星数曲线

```mermaid
xychart-beta
    title "anote-ai/Ourogen-Product 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-10"]
    y-axis "stars" 35 --> 37
    line [36, 36]
```

2026-11-22 36 → 2026-12-10 36（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `62ec126027b9` · [字段定义](../../DATASET.md)*
