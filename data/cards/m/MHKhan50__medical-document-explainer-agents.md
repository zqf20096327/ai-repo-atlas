# MHKhan50/medical-document-explainer-agents

⭐ 9 · Python · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/MHKhan50/medical-document-explainer-agents) · 个人维护

**本地多智能体助手：用通俗语言解释医疗文档并准备问诊问题**

本地运行的多智能体医疗文档解释与就诊准备工具：从 PDF/TXT/DOCX 提取文本，经顺序化 agent 流水线生成通俗概述、术语解释、 clinician 问题清单与安全审查，导出 Markdown 摘要。通过本地 Ollama 模型运行，不配置云端 LLM API。README 明确声明非诊断/治疗系统，版本 0.1.0 为原型，真实部署前需临床治理与安全审查。附一项基于 Cochrane 摘要的可读性实证研究。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 顺序 agent 流水线：文档摄取→通俗概述→术语解释→问题构建→安全审查
- 通过本地 Ollama 模型运行，不配置云端 LLM API
- 支持 PDF、TXT、DOCX 文本提取与 Markdown 导出
- 附基于 Cochrane 摘要对的实证可读性研究（3,568/411/480 对）

## 适用场景

- 就诊前把医疗检查报告转成自己能读懂的解释
- 整理一份向医生提问的问题清单
- 在不上传云端的前提下本地处理医疗文档

## 场景标签

`多智能体` `文档问答` `文档解析` · 领域:Agent 开发

## 证据(README 行号)

> L7: A local-first, multi-agent medical-document explainer and appointment-preparation assistant.
> L11: - Uses sequential agents for plain-language overview, terminology explanation, clinician-question preparation and s
> L12: - Runs through a local Ollama model; no cloud LLM API is configured.

## 星数曲线

```mermaid
xychart-beta
    title "MHKhan50/medical-document-explainer-agents 星数(近 4 点)"
    x-axis ["2026-12-26", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 5 --> 10
    line [6, 8, 9, 9]
```

2026-12-26 6 → 2027-01-01 9（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `2b95529d2cfd` · [字段定义](../../DATASET.md)*
