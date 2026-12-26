# MrErov/poseidon-agent

⭐ 3 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/MrErov/poseidon-agent) · [官网](https://poseidon-agent.apposters.com/) · 个人维护

**本地 CLI 元框架：给编码 Agent 加六阶段流程与审计门**

面向使用 Claude Code、Codex、OpenCode、Antigravity 的开发者，将编码 Agent 的运行纳入六个固定阶段（仓库映射、规格撰写、盲审、严格 TDD、垂直切片、漂移控制），保存可审查的工件，并在规格通过盲审前以确定性状态机阻止 TDD 阶段调用模型。支持六种执行后端（含 LiteLLM API 与 Herdr），提供写入范围与 TDD 证据等可选检查、JSONL/OTLP 可观测性。自述为 Alpha 阶段，非托管服务或沙箱，需 Python 3.10+ 或 Releases 独立二进制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 六阶段状态机：TDD 阶段在规格盲审通过前保持阻止
- 六种执行后端：claude-code/codex/opencode/antigravity/api(LiteLLM)/herdr
- YAML frontmatter 解析裁决，写入原子化工件
- 可选 scope_gate 与 evidence_mode 检查，OTLP/JSONL 可观测性

## 适用场景

- 为 Agent 编写的代码保留可审查的阶段工件与审计记录
- 在 TDD 开始前强制规格经过无历史上下文的盲审
- 对比最终代码与规格的漂移情况

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L21: **Status: Alpha (v4.7.0), under active development.** Poseidon Agent is an early-stage, self-hosted CLI for develop
> L60: - **Agent orchestrators and LLM frameworks** are for running or building multi-agent systems. Poseidon is a local C
> L80: - **Six executor backends with different prerequisites.** `claude-code` uses the local `claude` CLI; `codex` uses `

## 星数曲线

```mermaid
xychart-beta
    title "MrErov/poseidon-agent 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-25 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `fb1271847136` · [字段定义](../../DATASET.md)*
