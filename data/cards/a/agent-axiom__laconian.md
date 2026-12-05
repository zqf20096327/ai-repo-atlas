# agent-axiom/laconian

⭐ 10 · Python · Apache-2.0 · 推送 2026-09-18 · [GitHub](https://github.com/agent-axiom/laconian) · [官网](https://agent-axiom.github.io/laconian/) · 个人维护

**让 LLM 输出'最短完整回答'的 agent 技能与基准**

Laconian 是一个公开哲学项目，核心为一个可移植的 Markdown 技能文件（skills/if/SKILL.md），用于要求 agent 给出'最短但完整'的回答；配套一个开放基准，用于测试简洁性是否保留回答完整性。项目处于 pre-release 活跃开发阶段，提供无凭证的评测路径与可选的在线 provider 适配器，用 smoke 与 replay fixtures 验证评测流水线，尚未公布公开基准结果。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单一 Markdown 文件形式的可移植 agent 技能
- 配套开放基准测试简洁性与完整性的权衡
- 提供无凭证评测路径与可选在线 provider 适配器
- smoke/replay fixtures 验证评测流水线

## 适用场景

- 为 agent 挂载简洁回答风格技能
- 评测不同提示策略下的回答完整性与成本
- 参与简洁写作与响应质量的基准测试

## 场景标签

`提示工程` `模型评测` `AI 写作` · 领域:Agent 开发

## 证据(README 行号)

> L9: Laconian is a public philosophy project built around one portable Markdown skill and an open
> L10: benchmark for testing whether brevity preserves a complete answer.
> L16: Laconian is pre-release and under active development. It includes a credential-free evaluation

## 星数曲线

```mermaid
xychart-beta
    title "agent-axiom/laconian 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-05"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-04 10 → 2026-12-05 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `cad4ee4720cd` · [字段定义](../../DATASET.md)*
