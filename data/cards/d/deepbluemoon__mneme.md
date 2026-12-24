# deepbluemoon/mneme

⭐ 9 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/deepbluemoon/mneme) · [官网](https://deepbluemoon.github.io/mneme/) · 个人维护

**给编码 Agent 跨会话携带工作上下文的 SQLite 记忆库**

mneme 是一个本地运行的 Agent 记忆工具：通过 hook 采集 Claude Code、Codex、Cursor 等工具中的提示词，写入本地 SQLite 存储，并在写入前脱敏已知的密钥模式。新会话启动时注入 Core（工作偏好、摘要与近期记录）；未压缩记录超过 40 万 token 时分批摘要，原始记录保留，旧记录可通过 MCP 检索。支持插件、手动 hook 与独立 CLI 三种安装方式，压缩默认调用 claude CLI，可配置为本地摘要器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- hook 采集多工具提示词，新会话注入 Core 上下文
- SQLite 本地存储，写入前对 API key/token 等模式脱敏
- 超过 400,000 token 自动分批压缩，原始记录保留
- 提供 MCP 工具（context/search/timeline/get_records/record）

## 适用场景

- 在 Claude Code 与 Codex 之间切换时保留工作偏好
- 让新会话直接获得之前会话的摘要与偏好
- 需要检索历史提示词细节时通过 MCP 查询

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L9: mneme collects prompts from Claude Code, Codex, Cursor, and agy on your device. It turns them into summaries and **w
> L55: - **Start with context.** New sessions receive Core, which contains working preferences, summaries, and recent reco
> L59: - **Find details when you need them.** Agents can search older prompts with MCP.

## 星数曲线

```mermaid
xychart-beta
    title "deepbluemoon/mneme 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-24"]
    y-axis "stars" 5 --> 10
    line [6, 9, 9]
```

2026-12-18 6 → 2026-12-24 9（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `1fd654c4e913` · [字段定义](../../DATASET.md)*
