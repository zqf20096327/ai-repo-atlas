# ContextJet-ai/awesome-llm-observability

⭐ 60 · Python · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/ContextJet-ai/awesome-llm-observability) · 组织维护

**面向构建 LLM 应用的开发者：130+ 可观测性工具清单与 26 个 agent 技能**

由 ContextJet.ai 维护的 LLM 可观测性资源清单与技能包：收录 130+ 条 tracing/evals/monitoring/guardrails 类工具，用 GitHub API 定期刷新 star 数并标记 archived 或半年未更新的仓库，按开源/open-core/商业分色。仓库还附带 26 个 SKILL.md 格式的 agent 技能（如加 tracing、建评测集、降成本），部分由带单元测试的 Python 脚本支撑并在 CI 中验证，另附自研的 skillvitals 触发率测评工具和一份 vendor-neutral 的 OTel GenAI tracer。License 为 CC0。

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

- 130+ 条经核验的 LLM 可观测性工具，star 数由脚本从 GitHub API 定时刷新并标记失效仓库
- 26 个 SKILL.md agent 技能，覆盖 tracing、evals、漂移告警、PII 脱敏等任务
- 部分技能附带单元测试脚本并在 CI 验证，触发率经 skillvitals 测评
- 内置 genai_trace.py：vendor-neutral 的 OpenTelemetry GenAI tracer，带 PII 脱敏钩子

## 适用场景

- 为生产中的 LLM 应用挑选 tracing/评测/监控工具而不必逐个重新调研
- 让 coding agent 通过技能自动为应用加 tracing、建评测集或加 guardrails
- 对比 Langfuse/Phoenix/LangSmith 等平台的自托管与许可证约束
- 在金融等受监管场景下配置不泄露 PII 的合规 tracing

## 场景标签

`LLM 可观测性` `精选清单` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: **A current, hand-checked list of 130+ LLM observability tools, plus 26 agent skills you install in one command.**
> L16: The tooling for watching LLM apps in production is a fast-moving mess of overlapping projects, and every list I fou
> L35: Most lists stop at links. This one also ships 26 agent skills, the `SKILL.md` kind, so your coding agent knows how 

## 星数曲线

```mermaid
xychart-beta
    title "ContextJet-ai/awesome-llm-observability 星数(近 11 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-19", "2026-12-22", "2026-12-30", "2027-01-01"]
    y-axis "stars" 51 --> 61
    line [52, 53, 55, 56, 57, 58, 59, 60, 59, 60, 60]
```

2026-12-03 52 → 2027-01-01 60（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `407fa265795c` · [字段定义](../../DATASET.md)*
