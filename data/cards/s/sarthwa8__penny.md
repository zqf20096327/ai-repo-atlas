# sarthwa8/penny

⭐ 12 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/sarthwa8/penny) · [官网](https://penny-code.vercel.app) · 个人维护

**为 Claude Code/Codex 用户在发送前预估消息成本并管理用量**

以 CLI 与 Claude Code 插件形式提供的成本估算与用量管理工具：读取本地已有的会话记录，在状态行显示下一条消息的预估费用或计划配额占比、缓存剩余时间；基于会话已加载上下文给出精确下限，按模型分别学习个人历史成本分布给出区间。附用量统计、按行溯源 AI 会话（blame）、多 agent 共享项目笔记、跨 agent 会话交接、可设单会话支出上限。无遥测、无服务器，本地运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 发送前在状态行预估下一条消息成本（API 价格或计划 5 小时窗口占比）
- penny accuracy 用本人历史回放检验估算准确度
- penny blame 按行显示由哪个 AI 会话与提示词写出
- 一套项目笔记同步写入 CLAUDE.md/AGENTS.md/GEMINI.md/Cursor/Copilot 指令文件

## 适用场景

- 按 token 付费时控制编码 agent 的单次消息开销
- 在 Pro/Max 计划内追踪 5 小时窗口配额消耗
- 在 Claude Code 与 Codex 之间交接会话上下文
- 给编码 agent 设置硬性支出上限

## 场景标签

 · 领域:开发者工具/LLM 用量与成本管理

## 证据(README 行号)

> L4:  Know what your next message will cost before you send it.
> L15: Every message to a coding agent re-sends the whole session, so the same "fix the test" can cost a cent or a dollar,
> L88: Penny reads `~/.claude/projects` (or `CLAUDE_CONFIG_DIR`) and `~/.codex/sessions` (or `CODEX_HOME`). Adding an agen

## 星数曲线

```mermaid
xychart-beta
    title "sarthwa8/penny 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-16", "2026-12-25", "2026-12-26", "2026-12-30"]
    y-axis "stars" 2 --> 13
    line [3, 8, 10, 12, 12]
```

2026-12-02 3 → 2026-12-30 12（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `6c56617eae52` · [字段定义](../../DATASET.md)*
