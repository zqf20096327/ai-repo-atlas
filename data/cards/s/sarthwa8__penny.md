# sarthwa8/penny

⭐ 12 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/sarthwa8/penny) · [官网](https://penny-code.vercel.app) · 个人维护

**AI 编码 agent 的用量/归属/交接伴侣工具**

读取 Claude Code 与 Codex 等编码 agent 在本机保存的会话文件，提供本周用量统计、Codex 计划限额重置时间、逐行 AI 归属（blame）、跨 agent 共享项目笔记（写入 CLAUDE.md/AGENTS.md/GEMINI.md 等）以及会话交接（handoff/pickup）。通过 npm 安装为 CLI，也可作为 Claude Code 插件以斜杠命令使用；附带的自身 agent 基于 Claude Agent SDK，支持预算上限与消费账本。无遥测、无服务器，数据仅写入本地。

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

- 读取本地会话文件统计各 agent token 用量与 Codex 计划限额
- penny blame 将代码行归属到具体 AI 会话及当时的 prompt
- 一组项目笔记同步写入 CLAUDE.md、AGENTS.md、GEMINI.md、Cursor/Copilot 指令文件
- 会话交接：从上一会话生成一页 handoff 并在新会话续接

## 适用场景

- 查看本周 Claude Code 与 Codex 的 token 用量和计划额度
- 追溯某个文件每一行是哪个 AI 会话写的、当时的提示是什么
- 让多个编码 agent 共享同一套项目笔记
- 在不同 agent 之间交接未完成的任务

## 场景标签

 · 领域:开发者工具/AI 编码工具生态

## 证据(README 行号)

> L4:  The companion for your AI coding agents.
> L19: Penny answers those from the session files your agents already keep on your machine. It isn't another coding agent:
> L49: Penny reads `~/.claude/projects` (or `CLAUDE_CONFIG_DIR`) and `~/.codex/sessions` (or `CODEX_HOME`). Adding an agen

## 星数曲线

```mermaid
xychart-beta
    title "sarthwa8/penny 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-16", "2026-12-25", "2026-12-26", "2026-12-28"]
    y-axis "stars" 2 --> 13
    line [3, 8, 10, 12, 12]
```

2026-12-02 3 → 2026-12-28 12（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `86274311676c` · [字段定义](../../DATASET.md)*
