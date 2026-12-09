# skygazer42/ragvia

⭐ 629 · Python · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/skygazer42/ragvia) · [官网](https://skygazer42.github.io/ragvia/handbook/) · 个人维护 · 中文 README

**面向企业的 RAG 知识库平台：解析、治理、本体、混合检索与回归评测**

提供从文档解析、清洗治理、业务切块到向量/全文/图谱与本体索引、多通道混合召回、重排与逐句引用的企业知识流水线；覆盖 30 个解析后端、86 种切块策略、13 类重排器与 11 类企业本体资产。以 Docker Compose 一键启动或源码开发模式部署（Python 3.11+ FastAPI + Node.js 20+/pnpm Next.js），要求 4 核 CPU/16 GB RAM/50 GB 磁盘。内置 Golden 回归评测、消融对比与质量门禁，可经 External Knowledge API 接入 Dify。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 30 个解析后端、86 种切块策略、13 类重排器可按文档场景切换
- Milvus 向量 + BM25/稀疏/ColBERT/RRF 多通道混合召回与逐句引用溯源
- 企业本体建模、固定版本运行与知识库双向绑定，附问数 Skill 包
- Golden 回归评测集、消融对比、Trace 与质量门禁；提供 800 题公开复测数据

## 适用场景

- 搭建可审计、可回归验收的企业知识库问答系统
- 作为 Dify 应用的外部可治理知识层提供检索与证据
- 政务/工业文档的解析、治理、切块与入库流水线管理
- 对 RAG 链路做固定题集的回归评测与版本质量把关

## 场景标签

`RAG` `文档问答` `文档解析` `知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L3:  可观察、可替换、可回归的企业级 RAG 与语义知识基础设施 中文优先 · 从文档解析、清洗治理、企业本体到混合检索与回归门禁，每一步都可检查输入、输出与版本
> L84: - **多通道混合检索与引用溯源**：Milvus 向量 + 原生 BM25 / 稀疏召回 / ColBERT / RRF 融合与 13 类重排器，提供检索 Trace、逐句原文定位与 Evidence Capsule 契约。

## 星数曲线

```mermaid
xychart-beta
    title "skygazer42/ragvia 星数(近 2 点)"
    x-axis ["2026-12-07", "2026-12-09"]
    y-axis "stars" 628 --> 630
    line [629, 629]
```

2026-12-07 629 → 2026-12-09 629（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `b94216e3589b` · [字段定义](../../DATASET.md)*
