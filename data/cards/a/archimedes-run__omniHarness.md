# archimedes-run/omniHarness

⭐ 10 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/archimedes-run/omniHarness) · [官网]( https://www.archimedes.run/omniHarness) · 组织维护

**自托管多 agent 工作区：带策略引擎的分级操作审批**

自托管的 AI agent 工作区与 agent harness，在本机运行，提供主 agent 与子 agent 协作的多 agent 聊天、任务/项目账本、定时自动化、MCP 服务器与 Composio 工具接入，以及按调用分三级的策略引擎（只读执行、可逆写入带 Undo、发送/删除/消费类需用户按钮确认，无规则的工具拒绝执行）。面向想让 agent 用真实账户干活但不想交出全部权限的个人用户。基于 LangGraph/LangChain，Docker 为官方运行方式，需约 12 GB 磁盘与 8 GB 内存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 策略引擎按每次工具调用分三级：读执行、可逆写入带 Undo、危险操作等待用户确认
- 多 agent 聊天中可用 @ 引入 specialist agent，审批卡片内联呈现
- 会话监视器追踪本机 Claude Code 与 Codex 会话状态
- 长期记忆、Docker 沙箱、热加载 skills 与 Telegram/Slack/Discord 渠道

## 适用场景

- 让 agent 处理邮件、日历和 GitHub 但危险操作需我手动确认
- 定时执行晨报、收件箱分拣等自动化任务
- 同时监视多个编码 agent 会话的进展与等待状态

## 场景标签

`Agent 框架` `多智能体` `Agent 记忆` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L30: **OmniHarness** is an open-source, self-hosted **AI agent workspace and agent harness**. You run it on your own mac
> L41: Built on LangGraph and LangChain. Works with OpenAI, Anthropic, Google Gemini, DeepSeek, OpenRouter and self-hosted
> L119: Docker is the supported way to run OmniHarness.

## 星数曲线

```mermaid
xychart-beta
    title "archimedes-run/omniHarness 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-23"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-16 10 → 2026-12-23 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `a3830d32214e` · [字段定义](../../DATASET.md)*
