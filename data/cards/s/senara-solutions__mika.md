# senara-solutions/mika

⭐ 19 · Rust · MIT · 推送 2026-12-28 · [GitHub](https://github.com/senara-solutions/mika) · [官网](https://getmika.ai) · 组织维护

**自托管 AI 执行助理：记住承诺、主动跟进并编排 agent 团队**

Rust 编写的对话式 AI 助理，本地优先：记录用户告知的信息、跟踪承诺与偏好、维护人际关系笔记，通过持续内存（SQLite）+ LLM 实体抽取的知识图谱实现长期记忆。提供 TUI 终端模式，也可扩展为多客户容器化部署（每客户独立 SQLite，配 Telegram 集成）。内置 23 个工具（内存、提醒、任务、文件、技能注册），支持 MCP 客户端协议与多 agent 委派/团队工作流；技能系统基于文件系统与 Git 市场。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 持久化记忆与三层知识图谱（LLM 实体抽取与解析）
- 23 个内置工具 + 多 agent 委派/团队编排
- 技能系统：文件系统注册表 + Git 市场（mika skills install）
- CLI/Telegram/GitHub webhook 多通道，WhatsApp 计划中

## 适用场景

- 自托管个人助理，长期跟踪待办、承诺与人脉笔记
- 通过 Telegram 随时对话与接收主动提醒
- 多 agent 团队自动化工作流的个人部署

## 场景标签

`Agent 记忆` `多智能体` `AI 助手` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L3: AI executive assistant with persistent memory and per-customer container isolation.
> L60: |LLM|Multi-provider via `LlmProvider` trait — Anthropic, OpenAI, OpenRouter, Groq, Ollama, Mistral, Google, DeepSee

## 星数曲线

```mermaid
xychart-beta
    title "senara-solutions/mika 星数(近 10 点)"
    x-axis ["2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 9 --> 20
    line [10, 11, 12, 13, 14, 15, 17, 18, 19, 19]
```

2026-12-18 10 → 2027-01-02 19（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `44d4fb85d114` · [字段定义](../../DATASET.md)*
