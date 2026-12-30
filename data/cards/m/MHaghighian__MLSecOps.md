# MHaghighian/MLSecOps

⭐ 14 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/MHaghighian/MLSecOps) · [官网](https://mhaghighian.github.io/MLSecOps/) · 个人维护

**面向安全与 MLOps 团队的 AI/ML 全生命周期安全实践手册**

一个开源、可执行的 AI/ML/LLM/RAG/Agentic/MCP 及分布式训练系统安全工程手册，覆盖从变更发起、训练、发布到运行时监控与 SOC 的完整生命周期。核心机制包括 CP 1–10 十点控制模型、机器可验证的 Evidence Pack JSON Schema、OPA/Conftest 准入策略、in-toto 溯源模板与零依赖静态扫描器，主要以 ISO/IEC 27090:2026 为技术基线。提供英/波斯/中三语在线文档与 DOCX/PDF 手册下载；声明为独立社区项目，非 OWASP/NIST/ISO 官方标准，内置基准仅在合成数据集上验证。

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

- CP 1–10 十点生命周期控制模型与 CP 4/7/8↔CP 9 发布门禁
- 机器可验证的 Evidence Pack JSON Schema 与 OPA/Conftest 准入策略
- in-toto v1 + DSSE + Witness/Archivista 溯源模板与零依赖静态扫描器
- 英/波斯/中三语文档站点与 DOCX/PDF 手册，带 Sigstore 签名校验

## 适用场景

- 为 AI/ML 系统建立可执行的 CI/CD 安全发布门禁
- 为 LLM/RAG/Agent 系统做威胁建模与控制映射
- 为 Kubernetes 上的 vLLM 等负载做加固与合规证据准备

## 场景标签

`网络安全` `MLOps` · 领域:学习与行业

## 证据(README 行号)

> L13: **An open-source, executable engineering handbook for securing AI, ML, LLM, RAG, agentic, MCP, and distributed trai
> L15: Traditional DevSecOps leaves gaps around training data, model artifacts, non-deterministic LLM/agent behavior, and 
> L137: |**What is MLSecOps?**|Lifecycle security practices for AI/ML — extending DevSecOps to training data, models, LLMs

## 星数曲线

```mermaid
xychart-beta
    title "MHaghighian/MLSecOps 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-10", "2026-12-14", "2026-12-18", "2026-12-30"]
    y-axis "stars" 10 --> 15
    line [11, 12, 13, 14, 14]
```

2026-12-01 11 → 2026-12-30 14（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `577c6295b011` · [字段定义](../../DATASET.md)*
