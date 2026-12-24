# ContextJet-ai/awesome-llm-observability

⭐ 59 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/ContextJet-ai/awesome-llm-observability) · 组织维护

**面向 LLM 应用开发者的可观测性工具清单与 agent 技能包**

以 awesome list 形式维护的 LLM 可观测性资源库：收录 100+ 个 tracing、evals、监控、guardrails 类工具，按开源状态用图标标注，star 数由 CI 每周自动刷新；另附 26 个 SKILL.md 格式的 agent 技能，其中若干带经 CI 单测验证的 Python 脚本，覆盖接入 tracing、构建评估集、成本估算、幻觉检测、PII 脱敏等任务。安装为 Claude Code 插件或拷贝技能目录。作者自述因现有清单星标陈旧而自行核验条目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 收录 100+ LLM 可观测性工具，star 数由 CI 每周自动刷新
- 26 个 SKILL.md agent 技能，部分附带带单测的 Python 脚本
- 提供 9 个主流平台的自托管/许可/功能对比表
- 附 vendor-neutral 的 OpenTelemetry GenAI tracer 脚本 genai_trace.py

## 适用场景

- 为 LLM 应用选型 tracing/evals/监控平台
- 给 coding agent 安装可观测性相关技能
- 按自托管、许可等约束比较 Langfuse/Phoenix/LangSmith 等平台
- 参考指南为金融等受监管行业设计 LLM 观测方案

## 场景标签

`精选清单` `LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: **A current, hand-checked list of 100+ LLM observability tools, plus 26 agent skills you install in one command.**
> L35: Most lists stop at links. This one also ships 26 agent skills, the `SKILL.md` kind, so your coding agent knows how 
> L103: ## Platform Comparison (At a Glance)

## 星数曲线

```mermaid
xychart-beta
    title "ContextJet-ai/awesome-llm-observability 星数(近 11 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-06", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-19", "2026-12-22", "2026-12-24"]
    y-axis "stars" 49 --> 61
    line [50, 52, 53, 55, 56, 57, 58, 59, 60, 59, 59]
```

2026-11-25 50 → 2026-12-24 59（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `c418f2d9f3f4` · [字段定义](../../DATASET.md)*
