# CYNERGY-APP/paradox

⭐ 9 · Go · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/CYNERGY-APP/paradox) · [官网](https://cyn.ai) · 个人维护

**为 AI Agent 的 Markdown 指令文件做矛盾与冲突检测的分析引擎**

面向 AI Agent 的神经符号分析引擎：读取文件夹内的 Agent Markdown 文件（SOUL.md、AGENTS.md、工作流、技能），按标题分节并解析跨文件链接，用可插拔提取器抽取原子指令（主体、模态、动作、条件、时间约束），在跨文件间检测矛盾、模糊与逻辑冲突，并在浏览器中展示结构图、流图、指令图与冲突列表。每次运行存为 SQLite 快照。默认使用无需 API key 的 heuristic 关键词提取，可切换 Anthropic/OpenAI/DeepSeek 做 LLM 判定。当前为 MVP，环分析与形式求解器为下一阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 跨文件检测指令矛盾/冲突，输出 kind、verdict、解释与置信度
- 可插拔提取器：heuristic 关键词基线无需 API key，可接 Anthropic/OpenAI/DeepSeek
- 支持本地文件夹与 Git 仓库（shallow clone，token 经 AES-GCM 加密存储）
- 提供结构/流/指令三种 Cytoscape 图与冲突对比视图，REST API

## 适用场景

- 上线前检查 Agent 的指令文件中是否存在互相矛盾的规则
- 审计多文件工作流与技能间的逻辑冲突与优先级
- 离线用 heuristic 模式试跑分析流水线

## 场景标签

`代码审查` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: A framework-agnostic, neurosymbolic analysis engine for AI agents. Transforms natural-language instructions, workflo
> L12: - Extracts atomic directives (actor, modality, action, conditions, exceptions, temporal constraints) with a pluggab
> L100: |`PARADOX_LLM_PROVIDER`|`heuristic`|`heuristic`, `anthropic`, `openai` or `deepseek`.|

## 星数曲线

```mermaid
xychart-beta
    title "CYNERGY-APP/paradox 星数(近 4 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2027-01-01"]
    y-axis "stars" 3 --> 10
    line [4, 8, 9, 9]
```

2026-12-24 4 → 2027-01-01 9（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `4761fa91f0bb` · [字段定义](../../DATASET.md)*
