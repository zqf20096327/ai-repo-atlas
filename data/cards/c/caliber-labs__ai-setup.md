# caliber-labs/ai-setup

⭐ 1,334 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/caliber-labs/ai-setup) · [官网](https://trycaliber.ai) · 组织维护

**为 AI 编码 agent 统一同步生成配置、技能与 MCP 的 CLI**

定位为编码 agent 的上下文层：读取代码库后为 Claude Code、Cursor、Codex、OpenCode、GitHub Copilot 生成并持续同步 CLAUDE.md、Cursor 规则、AGENTS.md 等配置文件、技能与 MCP。核心机制包括：pre-commit 钩子按 diff 刷新上下文文件、无 LLM 的 caliber score 质量审计、跨 agent 的确定性同步（不覆盖手工编辑）、以及 Jev 工具调用评分压缩。需 Node 20+，bootstrap/评分/同步本地运行；每次写入先展示 diff 并备份到 .caliber/backups/，含遥测（可关闭）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一条命令为多个编码 agent 生成并持续同步配置/技能/MCP
- caliber score 无 LLM 审计配置（路径存在、命令真实、漂移检测）
- Jev 压缩：按工具调用评分丢弃陈旧项，消息逐字节保留
- 所有写入先展示 diff 并自动备份，支持 undo/uninstall 回滚

## 适用场景

- 团队在 Claude Code 与 Cursor 等工具间共享同一套项目规则
- 让 agent 配置随代码提交自动刷新避免漂移
- 压缩长会话时保留文件路径与约束等关键信息

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  The open-source context layer for coding agents.
> L18: Then, in Claude Code or the Cursor CLI, run `/setup-caliber`. Your agent writes `CLAUDE.md`, Cursor rules, `AGENTS.
> L20: Node 20+. Runs on your Claude Code, Cursor or OpenCode seat, or your own key for Anthropic, Vertex AI, OpenAI, Mini

## 星数曲线

```mermaid
xychart-beta
    title "caliber-labs/ai-setup 星数(近 13 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-19", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1326 --> 1336
    line [1327, 1329, 1330, 1331, 1332, 1334, 1333, 1334, 1335, 1334, 1335, 1334, 1334]
```

2026-12-14 1,327 → 2027-01-02 1,334（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `f5c4ba89deb7` · [字段定义](../../DATASET.md)*
