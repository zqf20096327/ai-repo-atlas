# mvplab-ai/agentdream

⭐ 46 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/mvplab-ai/agentdream) · [官网](https://agentdream.dev) · 个人维护

**为 AI agent 做睡眠期记忆整理的 CLI/库/MCP 服务**

读取 agent 现有记忆库（markdown 目录、JSON/JSONL、SQLite 等）与会话转录，经 load→redact→consolidate→verify→insights 流水线生成重组后的新库与报告：合并重复、替换过期值、引用转录行修正错误笔记、归纳新洞见；输入库只读，需用户审查后选择性接受，接受前自动备份。默认确定性规则引擎可离线运行，也可配 Anthropic/OpenAI/Ollama/lmstudio/vllm/claude-cli 后端，模型不可用时回退规则引擎。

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

- 记忆库只读、暂存新库+报告、dry-run 默认并支持部分接受/恢复
- 修正笔记附带转录 file:line 引文，操作有稳定 id 可选择性接受
- 确定性规则引擎零依赖离线运行，LLM 失败时自动回退
- 以 CLI/库/MCP server 三种形态提供，支持 Claude Code 插件

## 适用场景

- 清理 Claude Code 等 agent 中累积的重复与过期记忆笔记
- 把记忆整理作为 CI 步骤自动检测 drifted 笔记
- 本地离线（无模型）或用本地/云端模型批量整理记忆库

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L9: **Sleep-time memory consolidation ("dreaming") for any agent and any model — local-first, reviewable, zero dependenc
> L180: |**agentdream**|Sleep-time consolidation CLI / library / MCP server|Your machine (stdlib-only; optional local or A
> L210: |Deterministic heuristics|`deterministic` (default)|nothing|Offline, free, reproducible. Rule-based duplicate / co

## 星数曲线

```mermaid
xychart-beta
    title "mvplab-ai/agentdream 星数(近 14 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-24", "2026-12-26"]
    y-axis "stars" 17 --> 48
    line [19, 21, 24, 33, 34, 37, 40, 41, 42, 43, 44, 45, 46, 46]
```

2026-11-28 19 → 2026-12-26 46（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `7151baf785c1` · [字段定义](../../DATASET.md)*
