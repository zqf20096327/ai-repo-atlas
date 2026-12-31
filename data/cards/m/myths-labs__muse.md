# myths-labs/muse

⭐ 51 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/myths-labs/muse) · [官网](https://github.com/myths-labs/muse) · 组织维护 · 中文 README

**为 AI 结对编程提供 Markdown 角色与记忆治理系统**

MUSE 是一套基于纯 Markdown 的 AI 结对编程治理系统，附带 Python 连续性运行时。它在 AGENTS.md 等格式规范之上提供角色隔离、双层持久记忆（memory/ 短期 + MEMORIES.md 长期）、68 个技能、跨角色指令队列与仪表盘；通过 /resume、/save、/bye、/distill、/search 等命令管理跨会话上下文，每 10 轮交互静默自动保存防上下文溢出。通过安装脚本适配 Claude Code、Cursor、Windsurf、Gemini CLI 等多种客户端。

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

- 双层记忆：memory/ 日志快照 + MEMORIES.md 蒸馏经验，/distill 自动检测提醒
- 三级自动保存防御（每 10 轮静默保存、上下文红线检测、/resume crash 恢复）
- 68 个技能分 Always-on/Trigger/Lifecycle 三类加载，含技能晋升生命周期
- 单一安装脚本按工具生成不同格式（CLAUDE.md、.cursor/rules、AGENTS.md 等）

## 适用场景

- 让 AI 编码助手跨会话保留项目决策与进度
- 多人格角色分工（build/QA/growth）各持独立上下文
- 长对话压缩前自动保存关键信息并从崩溃中恢复

## 场景标签

`编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L35: MUSE is a Markdown-based governance system for AI pair programming, with a Python runtime for guarded continuity. I
> L82: **Works with**: Claude Code · OpenClaw · OpenCode · Cursor · Windsurf · Gemini CLI · Codex CLI · Copilot · Aider · 

## 星数曲线

```mermaid
xychart-beta
    title "myths-labs/muse 星数(近 9 点)"
    x-axis ["2026-12-02", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 38 --> 52
    line [39, 40, 41, 42, 44, 45, 48, 51, 51]
```

2026-12-02 39 → 2026-12-31 51（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `7bc6633e475b` · [字段定义](../../DATASET.md)*
