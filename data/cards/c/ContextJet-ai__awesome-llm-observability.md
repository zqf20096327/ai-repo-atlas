# ContextJet-ai/awesome-llm-observability

⭐ 60 · Python · NOASSERTION · 推送 2026-12-14 · [GitHub](https://github.com/ContextJet-ai/awesome-llm-observability) · 组织维护

**LLM 可观测性工具策展清单 + 26 个可安装的 agent 技能**

维护者自述因现有清单过期而自建：收录 100+ LLM 可观测性工具，按 tracing/evals/monitoring/prompt 管理等维度组织，以表格呈现自托管、许可证、OTel 原生等属性；星标数由 CI 每周从 GitHub API 自动刷新。仓库另附 26 个 SKILL.md 格式的 agent 技能，覆盖加追踪、建评测集、降成本、护栏、红队测试等，其中数个附带带单元测试的 Python 脚本，CI 验证触发表现，并提供 skillvitals 工具度量技能触发 F1。安装支持 Claude Code 插件、npx 拷贝或 clone 安装脚本。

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

- 100+ LLM 可观测性工具条目，星标数由 CI 每周自动刷新
- 26 个 SKILL.md agent 技能，覆盖追踪、评测、护栏、红队等
- 附 genai_trace.py：vendor-neutral 的 OpenTelemetry GenAI tracer，含 PII 脱敏钩子
- skillvitals 工具度量技能触发表现，附复现命令

## 适用场景

- 为 LLM 应用选型可观测性/追踪平台
- 给 coding agent 安装观测与评测类技能
- 按自托管、许可证等约束对比 Langfuse/Phoenix 等平台

## 场景标签

`精选清单` `LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: **A current, hand-checked list of 100+ LLM observability tools, plus 26 agent skills you install in one command.**
> L35: Most lists stop at links. This one also ships 26 agent skills, the `SKILL.md` kind, so your coding agent knows how 

## 星数曲线

```mermaid
xychart-beta
    title "ContextJet-ai/awesome-llm-observability 星数(近 11 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-11-26", "2026-12-06", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-19", "2026-12-20"]
    y-axis "stars" 48 --> 61
    line [49, 50, 52, 53, 55, 56, 57, 58, 59, 60, 60]
```

2026-11-21 49 → 2026-12-20 60（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `19fd68c9b18d` · [字段定义](../../DATASET.md)*
