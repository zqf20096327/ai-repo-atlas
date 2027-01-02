# Kyscn/longtemps-agent

⭐ 4 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Kyscn/longtemps-agent) · 个人维护 · 中文 README

**给 AI agent 提供带证据溯源的长期记忆与人格引擎**

面向 agent 宿主（host）的本地记忆引擎：保存原始文本与抽取声明，宿主可查询用户说过什么、何时适用、以及当前受众可展示哪些证据；发布受保护内容前由 DSH 适配器检查生成回复。核心基于 Python 标准库与 SQLite FTS5，支持权限与撤销管理，可选本地向量检索（如 qwen3-embedding 经 Ollama）。Python 以源码分发、无预构建 wheel；聊天生成与后台抽取需宿主或模型能力支持。README 同时给出实验结果、已知局限与五级验证流程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 源文本与抽取声明同存，回答需引用证据
- 权限检查、撤销与授权快照机制（单条撤销约 130ms）
- 可选本地向量检索，配置 Ollama 与 qwen3-embedding:0.6b
- 提供五级离线验证流程与已知局限清单

## 适用场景

- 为 AI agent 添加可审计的长期记忆
- 需要按受众控制证据可见性的对话宿主
- 本地离线环境下验证记忆与权限策略

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L1: # Longtemps v2.0.0 — Evidence-Grounded Long-Term Memory for AI Agents
> L5: Longtemps keeps source text alongside extracted claims. A host can ask what the user said, when it applied and which
> L17: Use Python 3.11+ with SQLite FTS5. Run from the source checkout or put its root on `PYTHONPATH`. The core uses the 

## 星数曲线

```mermaid
xychart-beta
    title "Kyscn/longtemps-agent 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-16 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `260fb15faa73` · [字段定义](../../DATASET.md)*
