# yuezhiai/jonex

⭐ 1,882 · Python · NOASSERTION · 推送 2026-12-04 · [GitHub](https://github.com/yuezhiai/jonex) · [官网](https://jonex.ai) · 组织维护 · 中文 README

**面向企业的多模态解析与本体驱动知识引擎平台**

Jonex 将多模态解析引擎与知识引擎整合为端到端企业 AI 知识平台：数据接入、文档/视频解析、本体知识编译、向量与图谱索引、带来源引用的检索、反馈闭环在统一治理系统中完成。子项目 Jonex Wiki 遵循 OKF 格式做 LLM 知识处理。部署以 Docker Compose 为主，需配置 OpenAI 兼容的 LLM/嵌入服务；许可为基于 Apache 2.0 附加条件的 Jonex Open Source License。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多模态解析：文档/视频本地处理（ASR、关键帧、视觉语言模型）或路由云端
- 本体编译+GraphRAG/LightRAG 图增强检索，输出带来源引用与推理轨迹
- Neo4j/Milvus 打包集成，多租户就绪，统一网关暴露 API
- MCP server 与 RAG-Anything/MinerU 可接入

## 适用场景

- 搭建带来源可溯的企业知识库问答系统
- 将文档和视频批量解析为可检索知识服务
- 为 Enterprise Agents 提供本体化的知识上下文服务

## 场景标签

`文档问答` `知识图谱` `RAG` `语音识别` · 领域:知识与检索

## 证据(README 行号)

> L30: Jonex unifies an all-in-one multimodal parsing engine with an AI-ready knowledge engine. Ontology compiles domain r
> L32: It is an end-to-end enterprise AI knowledge platform that turns raw content into reusable knowledge services. Jonex
> L227: - RAG-Anything and MinerU can be connected for multimodal content processing and document parsing

## 星数曲线

```mermaid
xychart-beta
    title "yuezhiai/jonex 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 1583 --> 1909
    line [1610, 1629, 1641, 1653, 1661, 1669, 1679, 1692, 1703, 1711, 1712, 1713, 1718, 1729, 1743, 1752, 1765, 1774, 1779, 1793, 1805, 1820, 1831, 1852, 1863, 1882, 1882]
```

2026-11-08 1,610 → 2026-12-08 1,882（+272）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `e9f69952e06c` · [字段定义](../../DATASET.md)*
