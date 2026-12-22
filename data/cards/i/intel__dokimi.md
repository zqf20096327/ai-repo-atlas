# intel/dokimi

⭐ 52 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/intel/dokimi) · [官网](https://intel.github.io/dokimi/) · 组织维护

**评测编码 agent 上下文资产是否有效的 A/B 实验工具**

面向编码 agent 的评估框架：对技能、MCP 文档源、agent profile 或仓库指引做开/关对照实验，同一评测集在有无该上下文条件下运行，由同一评分器打分并给出 p 值差异。支持新知 vs 已知内容分析（四种声明结局）、仓库陈旧指引扫描、技能缩短变体的知识保留比较、agent 运行回放与证据 scorecard。仓库扫描不调用模型；agent 实验需所选 provider 或已登录 harness 及容器环境。以 pip 包形式提供，Apache-2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 开/关双臂对照实验并输出带 p 值的差异判定
- 新知 vs 已知内容分析（四类声明结局：改善/已会/仍漏/变差）
- repo scan 不调用模型，可无 API key 预览评估
- AI-Ready badge 与十二项行动报告的 scorecard 构建

## 适用场景

- 技能作者检验技能是否真正改善 agent 回答
- 仓库维护者扫描陈旧指引并检查 agent 实际加载的内容
- 在 CI 中对失效指引设置门禁
- 评估者比较模型与 harness 的表现差异

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L7: Find out whether your agent's skills, documentation and repository instructions improve its work. Dokimi runs the sa
> L9: The same eval set runs on agent A as it is and on agent B with one change; the same grader scores both, and the diff
> L31: **Explore the full feature catalog →** Follow an agent’s trace, compare models and harnesses, find untested rules o

## 星数曲线

```mermaid
xychart-beta
    title "intel/dokimi 星数(近 10 点)"
    x-axis ["2026-11-23", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-18", "2026-12-22"]
    y-axis "stars" 38 --> 53
    line [39, 40, 41, 42, 44, 45, 48, 51, 52, 52]
```

2026-11-23 39 → 2026-12-22 52（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `0dcfaf694fc4` · [字段定义](../../DATASET.md)*
