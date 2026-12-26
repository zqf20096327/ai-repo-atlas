# wayofell/international-student-rag-agent

⭐ 4 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/wayofell/international-student-rag-agent) · 个人维护

**面向韩国留学生高校指南的双语 RAG 问答助手**

面向在韩留学生的英语/韩语 RAG 助手：基于 LangGraph agent 进行查询改写与检索，使用本地 Multilingual E5 嵌入（Hugging Face 下载约 135 MB）与 ChromaDB 向量库，答案中每个声明附句子级出处并经独立结构化模型调用做蕴含校验，无证据支撑时选择拒答。支持 PDF/TXT/Markdown 上传索引与查重。生成答案需配置 OPENAI_API_KEY；无 key 会话仍可检索和阅读原文段落。面向本地或小规模部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 句子级引用校验：单独的模型调用检查引文是否蕴含声明
- 无证据支撑时安全拒答（如示例中的宿舍费用问题）
- 本地 Multilingual E5 嵌入，无需嵌入 API
- 支持 PDF/TXT/Markdown 上传、元数据、索引与重复检测

## 适用场景

- 用英语查询仅以韩语发布的高校规则并核对原文
- 核对答案对应的韩语原句与发布方链接
- 上传自己的指南文档建立可检索知识库

## 场景标签

`RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L10: An open-source, citation-verified English-Korean RAG assistant for international students in South Korea. Ask in En
> L34: - A LangChain agent chooses a category and query, reads the tool result, and can reformulate its search. The first 
> L35: - Draft statements cite sentence keys. The server resolves each key against this turn's evidence and copies the ori

## 星数曲线

```mermaid
xychart-beta
    title "wayofell/international-student-rag-agent 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-26"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-18 4 → 2026-12-26 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `41d95bb62177` · [字段定义](../../DATASET.md)*
