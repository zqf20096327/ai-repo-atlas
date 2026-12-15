# paiva-l/lex_clt.ai

⭐ 4 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/paiva-l/lex_clt.ai) · 个人维护

**用 AI 帮巴西劳动者解析劳动法权益与诉讼流程**

Lexo.AI 是面向劳动法场景的问答服务：解释劳动者权益与诉讼流程，回答依据 CLT 法规、判例（TST/TRTs/STF）与先例库，并逐句标注出处。机制上由编排器协调 5 个智能体（分诊、检索、分析、改写、逐句验证），采用混合检索（BGE-M3 + RRF + reranker）、生成模型 fallback 与输入输出 guardrails；文档读取支持 PDF/照片经 PyMuPDF 与 RapidOCR 提取。向量库（约 4GB）不在仓库内，需单独 dump；声明不替代律师分析。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 5 个智能体流水线：分诊→混合检索→生成→改写→逐句验证，含重试回路
- 三个知识库：法规 65,086 段、判例 303,257 段、先例 1,493 条，pgvector 存储
- LGPD 合规：按目的同意、敏感数据脱敏、文档数分钟内删除
- 输出经冻结版本验证器与 guardrails，无出处陈述会被替换为安全回答

## 适用场景

- 劳动者想弄清自己劳动纠纷中的权益与流程
- 律所通过 API 接入劳动法问答能力
- 上传工资单/解雇通知等文件，获取带出处的解读

## 场景标签

`多智能体` `文档问答` · 领域:Agent 开发

## 证据(README 行号)

> L20: A **Lexo.AI** explica direitos e processos trabalhistas em linguagem simples. Cada resposta se apoia na legislação,
> L42: Um orquestrador coordena **5 agentes** (motor_agentes.md, código em `src/agentes/`):
> L32: |Perguntas sobre direitos|Busca nas três bases, redação pelo modelo de linguagem e conferência frase a frase; a res

## 星数曲线

```mermaid
xychart-beta
    title "paiva-l/lex_clt.ai 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-15"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-14 4 → 2026-12-15 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `5004675045d3` · [字段定义](../../DATASET.md)*
