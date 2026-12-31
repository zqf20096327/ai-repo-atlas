# Kromatic-Innovation/athenaeum

⭐ 14 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/Kromatic-Innovation/athenaeum) · [官网](https://kromatic.com) · 组织维护

**给 AI agent 的跨会话记忆层：分层编译与溯源记忆管道**

Athenaeum 是面向 AI agent 的外部记忆层：agent 通过 MCP 工具将观察以 append-only 方式写入日志，独立的编译器（librarian）将原始记录去重、合并为结构化实体 wiki，并经 per-turn recall 钩子按轮注入相关切片。冲突按九级来源优先级裁决，无法解决的进入人工 decisions 队列；recall 默认 fail-closed 按 access 策略限制可见范围。编译可复用已登录的 claude CLI 或 Anthropic API key，后台任务带单写锁与每轮/每日花费上限。需 Python 3.13+，通过 uv 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- append-only 写入 + 单一编译器写 wiki，合并与删除可在 7 天撤销窗口内回退
- 每条声明携带来源，按九级优先级解决冲突，未决项进入人工 decisions 队列
- per-turn recall 无需工具调用即按轮注入相关记忆切片
- 编译走 claude CLI 登录或 ANTHROPIC_API_KEY，后台任务有 $10/轮、$20/日默认花费上限

## 适用场景

- agent 长期协作中的人物、项目、决策记忆积累超出其原生记忆文件容量
- 需要知道每条事实来自何处才能据此行动的客户/关系记忆管理
- 多个 agent 与人类共同写入同一知识库并需冲突仲裁
- 受限 agent 只能访问白名单范围、不能触及 PII 或机密页面的场景

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L140: Athenaeum is a memory layer that sits outside any one agent session. Agents **write**
> L226: such as ChatGPT or the Grok apps, can't reach a stdio memory server at all.

## 星数曲线

```mermaid
xychart-beta
    title "Kromatic-Innovation/athenaeum 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-27", "2026-12-31"]
    y-axis "stars" 12 --> 15
    line [13, 14, 14]
```

2026-12-02 13 → 2026-12-31 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `6915895e67df` · [字段定义](../../DATASET.md)*
