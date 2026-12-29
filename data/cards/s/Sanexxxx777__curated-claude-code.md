# Sanexxxx777/curated-claude-code

⭐ 15 · MIT · 推送 2026-12-07 · [GitHub](https://github.com/Sanexxxx777/curated-claude-code) · [官网](https://shulgin.is-a.dev) · 个人维护

**为 Claude Code 提供精选技能、安全护栏与自我改进循环**

面向 Claude Code 用户的一套精选技能包：可复制到 ~/.claude/ 的 10 个技能（工具评估、声明分级、目标循环、安全审计、发布前检查等）、2 个 agent 与 5 组行为规则，外加文件式记忆与四层学习机制——用户纠正写入记忆、发现沉淀为技能、新工具须经 /vet 门控准入且安全为阻断步骤。明确不使用自动运行 hooks，安装方式为手动 git clone 后按需复制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- /vet 准入门控：相关性→安全（阻断）→去重→ROI→结论的单管线评估
- 四层自我改进机制：纠正→记忆→技能→门控准入，含技能晋级门槛
- adversarial-verifier 与 tool-scout 两个内置 agent（只读、默认怀疑）
- 16 个配套单文件工具（secret-fence、slopcheck、ground-check 等）

## 适用场景

- 评估是否采纳新的工具/技能/MCP 时走结构化安全管线
- 为团队建立可积累、可沉淀的 Claude Code 使用纪律
- 发布或 push 前对 web 应用与提交内容做安全检查

## 场景标签

`提示工程` `精选清单` · 领域:Agent 开发

## 证据(README 行号)

> L3:  A small, vetted, self-evolving harness for Claude Code — curated, not dumped.
> L21: - ✅ A **method** (`/vet`) for deciding what to adopt, and a registry so you never evaluate the same tool twice.
> L22: - ✅ A **self-evolution loop** — corrections become memory, findings become skills, the stack stays clean.

## 星数曲线

```mermaid
xychart-beta
    title "Sanexxxx777/curated-claude-code 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-07", "2026-12-29"]
    y-axis "stars" 14 --> 17
    line [16, 15, 15]
```

2026-11-30 16 → 2026-12-29 15（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `921d25a99d6f` · [字段定义](../../DATASET.md)*
