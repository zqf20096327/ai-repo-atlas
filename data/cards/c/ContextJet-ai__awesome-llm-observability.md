# ContextJet-ai/awesome-llm-observability

⭐ 53 · Python · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/ContextJet-ai/awesome-llm-observability) · 组织维护

**面向 LLM 应用开发者的可观测性工具清单与 Agent 技能包**

人工核验的 LLM 可观测性工具清单，条目按 tracing、evals、guardrails 等类别组织，标注开源/开放核心/商业属性，星标数由 CI 每周自动刷新。除链接外附带 26 个 SKILL.md 格式的 agent 技能，覆盖接入 tracing、构建评测集、幻觉检测、成本优化、红队测试等任务；部分技能带 Python 实现与单元测试，并附 skillvitals 触发率校验工具。另含平台对比表与金融合规指南。安装途径为 Claude Code 插件、npx 拷贝或 git clone 脚本。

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

- 100+ 条人工核验的 LLM 可观测性工具，星标数由 CI 每周自动刷新
- 26 个 agent 技能，部分带可运行且经单元测试的 Python 实现
- skillvitals 工具校验技能触发率（报告平均触发 F1 0.99）
- OpenTelemetry GenAI 规范对齐与供应商中立 tracer（genai_trace.py）

## 适用场景

- 为 LLM 应用选型 tracing/评测平台时避免重新调研全生态
- 让编码 agent 直接完成加 tracing、建评测集、降成本等任务
- 上线前对 LLM 应用做幻觉检测、guardrails 与红队测试
- 评估技能对指令的触发准确性

## 场景标签

`精选清单` `LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: **A current, hand-checked list of 100+ LLM observability tools, plus 26 agent skills you install in one command.**
> L16: The tooling for watching LLM apps in production is a fast-moving mess of overlapping projects, and every list I fou

## 星数曲线

```mermaid
xychart-beta
    title "ContextJet-ai/awesome-llm-observability 星数(近 9 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-23", "2026-11-26", "2026-12-06", "2026-12-07"]
    y-axis "stars" 42 --> 54
    line [43, 46, 47, 48, 49, 50, 52, 53, 53]
```

2026-11-07 43 → 2026-12-07 53（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `a915c85d1408` · [字段定义](../../DATASET.md)*
