# keerzzz/Omnixa

⭐ 15 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/keerzzz/Omnixa) · 个人维护 · 中文 README

**开源多 Agent AI 工作台：编码、工作流与自定义 Agent 编排**

本地优先的多 Agent AI 工作台，同一引擎提供桌面端（Electron）、Web、TUI 与 CLI 四种界面，共享本地 SQLite + SSE 会话服务器。提供编码（build/plan）、资产工作室、结构化工作流、自定义 Agent、个人助理五种工作模式；支持 meta 协调器做子任务委派、可验证目标与定时任务；通过 MCP、PTY 终端与浏览器自动化连接工具。模型接入层支持多家服务商与 OpenAI 兼容端点。Custom 模式默认关闭，需服务器进程设置环境变量开启。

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

- 五种工作模式：Coding/Chat/Work/Custom/Assistant
- Meta-Agent 编排：子会话委派、多模型 Judge 审查、可验证目标与调度
- Desktop/Web/TUI/CLI 四端共用一个本地 SQLite + SSE 会话服务器
- 写入前执行声明、持久收件队列与步级恢复，重启后工作不丢失

## 适用场景

- 让 Coding Agent 修复一个失败的测试或做架构分析
- 用八种内置预设生成 PRD、文献综述、竞品简报等结构化文档
- 编排多 Agent 团队完成多步骤任务并追踪交付物
- 本地管理个人知识库、笔记与定时提醒

## 场景标签

`多智能体` `编码 Agent` `工作流自动化` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L6:  An open-source multi-agent AI workbench for coding, structured workflows, and custom agent orchestration across Des
> L18: Instead of locking AI inside a single chat box or a single-purpose coding loop, Omnixa provides a unified local-fir
> L42:  - Connect **Anthropic, OpenAI, Google Gemini, DeepSeek, OpenRouter, Ollama**, or any OpenAI-compatible provider wi

## 星数曲线

```mermaid
xychart-beta
    title "keerzzz/Omnixa 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-17", "2027-01-02"]
    y-axis "stars" 13 --> 16
    line [14, 15, 15]
```

2026-12-04 14 → 2027-01-02 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `98d6339591c0` · [字段定义](../../DATASET.md)*
