# mvplab-ai/agentdream

⭐ 45 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/mvplab-ai/agentdream) · [官网](https://agentdream.dev) · 组织维护

**给 AI agent 做睡眠期记忆整理的 CLI/库/MCP 服务器**

读取 agent 已有的记忆存储（markdown 文件夹、JSON/JSONL、SQLite、stancelog）与近期会话记录，生成一份重组后的新存储与报告：合并重复条目、用会话证据引用修正过期或错误笔记、归纳跨会话规律。输入存储只读不变，操作以带稳定 id 的形式分阶段写入，用户审阅后选择性接受，接受前先备份。默认用确定性规则引擎离线运行，可切换 Anthropic/OpenAI API、本地模型（Ollama/LM Studio/vLLM）或 Claude Code 登录，模型不可用时回退到规则引擎。提供 CLI、Python 库与 MCP 服务器，含 Claude Code 技能与钩子集成。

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

- 规则引擎默认离线运行，无依赖、可复现
- 修正笔记时引用会话记录的 file:line 作为证据
- dry-run 默认，接受/部分接受/丢弃/恢复，输入存储只读
- 以 CLI、库与 MCP 服务器三种形式提供

## 适用场景

- 清理 Claude Code 项目记忆中堆积的重复与过期笔记
- 在会话结束后自动对记忆库做一次后台整理（dry run）
- 用本地模型或 API 模型做大规模记忆库的去重与纠错

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L9: **Sleep-time memory consolidation ("dreaming") for any agent and any model — local-first, reviewable, zero dependenc
> L19: plus recent session transcripts and produces a **new, reorganized store** and a report: duplicates merged,
> L159: |**agentdream**|Sleep-time consolidation CLI / library / MCP server|Your machine (stdlib-only; optional local or A

## 星数曲线

```mermaid
xychart-beta
    title "mvplab-ai/agentdream 星数(近 12 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-18"]
    y-axis "stars" 17 --> 47
    line [19, 21, 24, 33, 34, 37, 40, 41, 42, 43, 44, 45]
```

2026-11-28 19 → 2026-12-18 45（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `21261a424528` · [字段定义](../../DATASET.md)*
