# ContextJet-ai/awesome-llm-observability

⭐ 52 · Python · NOASSERTION · 推送 2026-11-16 · [GitHub](https://github.com/ContextJet-ai/awesome-llm-observability) · 组织维护

**LLM 可观测性工具清单+26个 agent 技能，帮开发者构建可靠 LLM 应用**

手工核验的 LLM 可观测性工具清单（100+ 条），按 tracing、evals、监控、guardrails 等主题组织，标注开源/商业与许可证，star 数由 CI 每周自动刷新。除链接外还附带 26 个 SKILL.md 格式的 agent 技能，覆盖加追踪、建评估集、降成本、漂移告警等任务；其中若干技能附带通过 CI 单元测试的 Python 脚本，另有 skillvitals 工具测量技能触发率。安装方式支持 Claude Code 插件、复制到任意 agent 技能目录或运行安装脚本。面向开发与运维 LLM 应用的工程师。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 100+ 条手工核验的 LLM 可观测性工具，star 数 CI 每周自动刷新
- 26 个 SKILL.md agent 技能，含带单元测试的可运行 Python 脚本
- skillvitals 工具测量技能触发 F1（自报 llama-3.1-8b 上平均 0.99）
- 平台对比表覆盖 Langfuse/Phoenix/Opik/LangSmith 等的自托管与许可证信息

## 适用场景

- 为 LLM 应用选型可观测性/追踪平台
- 让 coding agent 自动给应用加追踪、评估或 guardrails
- 定位 agent 出错、变慢或烧 token 的原因
- 治理 LLM 调用成本与 PII 合规

## 场景标签

`LLM 可观测性` `精选清单` · 领域:评测与运维

## 证据(README 行号)

> L3: **A current, hand-checked list of 100+ LLM observability tools, plus 26 agent skills you install in one command.**
> L35: Most lists stop at links. This one also ships 26 agent skills, the `SKILL.md` kind, so your coding agent knows how 
> L121: ## Tracing & Observability Platforms

## 星数曲线

```mermaid
xychart-beta
    title "ContextJet-ai/awesome-llm-observability 星数(近 10 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-23", "2026-11-26", "2026-11-30"]
    y-axis "stars" 42 --> 53
    line [43, 45, 43, 46, 47, 48, 49, 50, 52, 52]
```

2026-10-28 43 → 2026-11-30 52（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `0a26b5a60161` · [字段定义](../../DATASET.md)*
