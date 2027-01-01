# PedramNoSkill/context-passport

⭐ 3 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/PedramNoSkill/context-passport) · [官网](https://pedramdev.org) · 个人维护

**在 Claude Code/Codex/Cursor/Gemini 间交接会话上下文的本地 CLI**

将 Claude Code、Codex、Claude web、ChatGPT 或 Markdown 会话打包为可审查的交接包：提取目标、决策、进展、阻塞项与下一步，附带真实测试退出码与可选 Git 只读快照，每条内容回链到来源消息。输出 HANDOFF.md、离线 review.html 与 schema 校验的 passport.json 三个文件。零运行时依赖、无 API key、无网络调用，全部本地执行，写入前自动脱敏凭据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种本地输出：HANDOFF.md、离线 review.html、passport.json
- 只读 Git 快照并排除 .env/密钥等敏感文件
- 自动脱敏私钥、GitHub/OpenAI/AWS 等 token 与 JWT
- 支持 5 种会话输入格式与 claude/codex/cursor/gemini/generic 输出目标

## 适用场景

- 在 Claude Code 中遇到限流，把上下文交接给 Codex 或 Cursor 继续
- 让第二个 AI 工具复核当前调试进展而不重述背景
- 团队内分享带真实测试证据与来源引用的会话记录

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L28: **Zero runtime dependencies. Zero API keys. Zero network calls.** Everything runs locally using the Python standard
> L74: - **Opt-in local session discovery (`sessions` & `--latest`):** Browse recent `~/.claude/projects` and `~/.codex/se
> L85: |Claude Code session JSONL|`--format claude-code` or `auto`|

## 星数曲线

```mermaid
xychart-beta
    title "PedramNoSkill/context-passport 星数(近 2 点)"
    x-axis ["2026-12-28", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-28 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `5bc3bdbf5616` · [字段定义](../../DATASET.md)*
