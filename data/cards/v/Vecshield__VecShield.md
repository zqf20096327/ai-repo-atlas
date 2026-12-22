# Vecshield/VecShield

⭐ 20 · Python · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/Vecshield/VecShield) · [官网](https://vecshield.org/) · 组织维护

**为向量库与 RAG 管线提供安全合规扫描的开源工具**

VecShield 由两部分组成：一个可在自有代码中调用的检测库（vecshield），在嵌入前拦截敏感数据；以及一个带 Web 控制台的服务端（vecshield_platform），连接已有向量存储进行评估。评估运行五类引擎：内容扫描（PII/PHI/支付数据/凭据）、安全态势、完整性（提示注入、投毒、嵌入异常）、访问控制与合规映射（GDPR/HIPAA/PCI-DSS 等）。README 明确声明检测不等于法律合规，并提供面向 CI 的退出码。数据保留在用户自有基础设施内，默认关闭遥测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 检测库与服务端双形态，库可独立使用
- 五引擎评估：扫描/态势/完整性/访问/合规
- 面向 CI 的退出码，部分不可读的存储不判为通过
- 支持 chroma/pgvector/qdrant/weaviate/milvus/pinecone 等连接器

## 适用场景

- 嵌入前拦截包含 PII 的文本块进入管线
- 审计已落库的向量存储中的敏感数据
- 在 CI 流水线中做安全检查门禁
- 为 GDPR/HIPAA 等合规审计收集证据

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L7:  Open-source security and compliance scanning for vector databases and RAG pipelines.
> L25: - **A detection library** (`vecshield`) you call from your own code to keep
> L103: An assessment runs five engines over a store:

## 星数曲线

```mermaid
xychart-beta
    title "Vecshield/VecShield 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-23 20 → 2026-12-22 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `3c300b23a0b6` · [字段定义](../../DATASET.md)*
