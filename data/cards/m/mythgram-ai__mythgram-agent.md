# mythgram-ai/mythgram-agent

⭐ 21 · TypeScript · MIT · 推送 2026-11-20 · [GitHub](https://github.com/mythgram-ai/mythgram-agent) · [官网](https://mythgram-ai.github.io/mythgram-agent/) · 个人维护

**面向个人用户的通用 AI agent 工作区，本地运行**

通用 AI 助手与执行 agent 的浏览器工作区：React/Vite 前端控制台加 TypeScript/Express 后端，状态存于 SQLite。agent 可读写文件、执行 shell、搜索网页、管理持久记忆与知识库、组建多 agent 团队与定时任务，并支持 Telegram/Discord/Slack 消息接入与 MCP/Composio 连接器。通过 npm 单包分发，CLI 启动内置守护进程自动重启应用。README 提示后端当前无认证层，需在可信环境运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ReAct 式流式 agent 聊天，支持停止/恢复与事件历史持久化
- 托管与本地模型 provider 注册表，可自定义 OpenAI 兼容端点
- 多 agent 团队与 CEO 式协调 agent，持久记忆与知识库
- ACP 协议桥：Zed 等编辑器可通过 stdio 驱动

## 适用场景

- 在本地文件夹上让 agent 探索项目、编辑文件并执行命令
- 配置定时任务并通过 Telegram/Discord/Slack 与 agent 交互
- 在 Zed 编辑器中通过 ACP 协议驱动 agent 工作区

## 场景标签

`AI 助手` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: Mythgram AI is a general-purpose AI assistant and action-taking agent workspace—not just a coding chatbot. It can he
> L5: The browser-based console brings chat and workspace management together: configure agents and models, review convers
> L7: Mythgram is published as a single npm package with a `mythgram` CLI. The package bundles the backend **and** a prebu

## 星数曲线

```mermaid
xychart-beta
    title "mythgram-ai/mythgram-agent 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-05", "2026-12-16", "2026-12-21", "2026-12-24"]
    y-axis "stars" 20 --> 26
    line [24, 25, 24, 22, 21, 21]
```

2026-11-25 24 → 2026-12-24 21（-3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `e18c08f518e3` · [字段定义](../../DATASET.md)*
