# Briella009/BGNexa-AI

⭐ 36 · Python · MIT · 推送 2026-10-27 · [GitHub](https://github.com/Briella009/BGNexa-AI) · [官网](https://bgnexa-ai.streamlit.app/) · 个人维护 · 中文 README

**给 GRC/隐私/安全团队做证据溯源的就绪评估工作台**

面向 GRC、内部审计、网络安全保障、隐私团队的开源证据智能工作台：解析 PDF/DOCX/TXT/Markdown 证据并哈希登记，用本地 TF-IDF 检索配证据，可选 LLM 生成结构化判断，输出 supported/partially_supported 等就绪状态与双分数（临时就绪度与已解决覆盖率）。适用性规则与 LLM 隔离，提示注入类段落被拦截，人工复核保留最终确认权；v0.5 增加保证工作区，把评估转为可追踪的工作计划并支持 CSV 导出。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本地 TF-IDF 检索无需 API key，可选 OpenAI/Groq 生成判断
- 适用性判定在 LLM 之外，提示注入类段落被拦截并禁止自动判断
- 双分数设计防止部分已解决子集夸大总体就绪度
- 7 个框架包（NDPA/GAID/CBN×2/ISO 27001/NIST CSF/GDPR）类型保持区分

## 适用场景

- 上传合规证据生成可追踪的就绪评估与整改队列
- 为 ISO 27001 或 NIST CSF 准备内部审计工作计划
- 在无 API key 的本地模式下做人工证据复核

## 场景标签

`RAG` `网络安全` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L19: BGNexa AI is an open-source, source-traceable evidence intelligence and assurance workspace for cybersecurity, priv
> L57: 1. **Applicability** — deterministic organisation/profile rules decide what can be assessed; the LLM cannot declare
> L60: 4. **Evidence judgement** — optional structured-output AI can review retrieved evidence, but quality guardrails and

## 星数曲线

```mermaid
xychart-beta
    title "Briella009/BGNexa-AI 星数(近 3 点)"
    x-axis ["2026-11-11", "2026-11-22", "2026-12-10"]
    y-axis "stars" 34 --> 37
    line [35, 36, 36]
```

2026-11-11 35 → 2026-12-10 36（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `bcc9df15b061` · [字段定义](../../DATASET.md)*
