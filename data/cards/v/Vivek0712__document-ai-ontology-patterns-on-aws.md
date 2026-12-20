# Vivek0712/document-ai-ontology-patterns-on-aws

⭐ 5 · Python · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/Vivek0712/document-ai-ontology-patterns-on-aws) · 个人维护

**企业文档 RAG 的可复用模式集：答案逐条溯源到页面区域**

仓库收录五个针对业务文档 RAG 的模式（版面感知抽取、带不变量的证据单元、本体驱动分类、摄入期元数据与查询内过滤、resolve-retrieve-hop-assemble-cite 的 agent 流程），并附带参考流水线 Provenant。每个答案中的数字绑定到页码加边界框的可核验区域；提供对照 lane（文本层+固定分块）与新 lane 的同题对比。可在本地无 AWS 账号离线运行（moto/pyoxigraph 等替身），也可部署到 AWS（Bedrock、Neptune、AgentCore）。v0.1 中 Provenant 领域文件仍与通用代码混在根目录，迁移到 domain pack 属后续计划。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 五个可复用文档 RAG 模式，各配方法论页与 Quickstart
- 答案引用绑定页码+bounding box 的可打开核验区域
- 本地离线模式：AWS 服务以 moto/pyoxigraph/pypdfium2 等标注替身运行
- 双 lane 对照评估与 golden set 评测框架，含 PII 门控

## 适用场景

- 在受监管工作流中让每个报告数字都能追溯到原文页面区域
- 参考其模式改造自己业务的文档 RAG 预处理与检索流程
- 在本地离线复现对比版面抽取与固定分块的效果差异

## 场景标签

`RAG` `知识图谱` `模型评测` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: This repository holds five reusable patterns for retrieval-augmented generation (RAG) over business documents.
> L91: |1|**Layout-aware extraction**|Extract regions with roles and bounding boxes, never a flat text stream|Ingestion|Me
> L121: The same stage code also runs **locally**, in process, with labeled stand-ins for the AWS services. The table in

## 星数曲线

```mermaid
xychart-beta
    title "Vivek0712/document-ai-ontology-patterns-on-aws 星数(近 3 点)"
    x-axis ["2026-12-05", "2026-12-13", "2026-12-20"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-05 4 → 2026-12-20 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `9b13e1289009` · [字段定义](../../DATASET.md)*
