# origin-corps/origin-router

⭐ 7 · JavaScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/origin-corps/origin-router) · [官网](https://origin-labs-ai.vercel.app/projects/side-projects/origin-router) · 组织维护

**本地 AI 网关：一个端点接入 192+ 提供商并自动路由回退**

OriginRouter 是运行在本机的 OpenAI/Anthropic 兼容网关，将 Claude Code、Cursor、Cline 等客户端指向 localhost:20128，由本地决策层（Panda 评分、Jev 分类、座位公平与层级偏置）为每个请求选择当前健康的提供商；支持 24 种路由策略、Fallback/Round Robin/Smart Router/Fusion 组合、失败降级冷却、并发队列与对冲启动，附带用量追踪与 Token Saver 仪表盘，数据（SQLite/密钥/日志）全部存于本地 ~/.or 目录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单端口接入 192+ 提供商、24 种路由策略，上游错误不透传给客户端
- 本地路由决策层：Panda 成功率评分 + Jev 任务分类 + 座位公平/层级偏置
- Combo 命名多模型，支持 Fallback/Round Robin/Smart Router/Fusion 策略
- Token Saver 仪表盘与用量追踪，Docker/安装包/便携包/源码多种安装路径

## 适用场景

- 让多个编码 Agent 共用本地网关并在提供商故障时自动回退
- 一个付费 key 配合免费额度，按任务难度分配到不同模型档位
- 统一管理多提供商密钥并追踪用量与 token 消耗

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5:  **One endpoint for every AI provider. Never stop coding.**
> L7:  Route across **192+ providers** and **24 routing strategies** from a single local port, fold months-long conversati
> L23: Point Claude Code, Cursor, Codex, Cline, Gemini CLI, OpenCode, Copilot, Antigravity — anything that speaks OpenAI o

## 星数曲线

```mermaid
xychart-beta
    title "origin-corps/origin-router 星数(近 5 点)"
    x-axis ["2026-12-06", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-19"]
    y-axis "stars" 2 --> 8
    line [3, 5, 6, 7, 7]
```

2026-12-06 3 → 2026-12-19 7（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `02d9b05b84f7` · [字段定义](../../DATASET.md)*
