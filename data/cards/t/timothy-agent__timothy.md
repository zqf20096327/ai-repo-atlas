# timothy-agent/timothy

⭐ 62 · Go · AGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/timothy-agent/timothy) · [官网](https://timothy-agent.github.io/docs/) · 组织维护

**自托管个人 AI 代理控制平面：在自己的基础设施上运行私人代理**

以 Docker Compose 部署的 Go 微服务加 React 界面，为个人运行常驻 AI 代理：代理可执行研究、报告写作、编码任务、读取邮箱与日程、维护跨会话记忆，并经 Telegram/邮件/webhook/GitHub 交付结果。核心机制包括按角色路由模型的内部 LLM gateway（含自动回退与逐调用成本记账）、pgvector 记忆服务、任务级 Docker/K8s 沙箱编码执行、本地 whisper 语音输入。当前为 alpha 阶段，版本间可能有破坏性变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 角色化模型路由 gateway：按 decide/summarize/default/coding 分流，支持跨服务商有序回退
- 编码任务在隔离沙箱内独立 git 分支执行并验证
- 事件溯源会话：崩溃/重启后精确回放
- 可把敏感内容钉到本地模型、API key 加密存储

## 适用场景

- 让代理定时读邮箱和日程并推送每日摘要
- 交给它研究/写报告/修 bug 的无人值守任务
- 把例行工作路由到低成本模型并设预算告警
- 在自己服务器上托管私人知识库问答

## 场景标签

`AI 助手` `模型网关` `文档问答` · 领域:Agent 开发

## 证据(README 行号)

> L16: Timothy runs on your hardware and works for you around the clock. Shape agents with their own model, tools and know
> L29: |**Give it real work**|Hand Timothy a task (research a topic, write a report, fix a bug) and it works unattended: p
> L78: |`gateway`|Internal LLM gateway: multi-provider routing, cost ledger|

## 星数曲线

```mermaid
xychart-beta
    title "timothy-agent/timothy 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-12-17", "2026-12-21"]
    y-axis "stars" 60 --> 63
    line [61, 62, 62]
```

2026-11-22 61 → 2026-12-21 62（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `eb5d3e9edcf7` · [字段定义](../../DATASET.md)*
