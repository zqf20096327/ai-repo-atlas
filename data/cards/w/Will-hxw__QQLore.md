# Will-hxw/QQLore

⭐ 22 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/Will-hxw/QQLore) · [官网](https://github.com/Will-hxw/QQLore/tree/main/docs) · 个人维护 · 中文 README

**QQ 群聊记录的本地 RAG 检索与 Agent 问答系统**

基于 TypeScript/Node.js 的本地化 IM 聊天记录分析系统：从 QQ NT 桌面客户端本地数据库读取聊天记录（Windows x86_64 / macOS Apple Silicon，Linux 暂不支持），经消息清洗、会话划分、bge-m3 向量化后组织为消息-事件-主题三层知识结构。检索采用查询规划、混合召回（稠密+稀疏）、重排、上下文构建四阶段流水线，Agent 以 ReAct 方式调用语义检索、SQL 筛选、话题追踪等工具并输出带消息引用的回答。兼容 OpenAI 兼容 API 配置生成模型，Ollama 为必需的本地 Embedding 服务。提供 React WebUI 与 Docker Compose 部署，但 data-provider 模块必须在宿主机运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 消息-事件-主题三层知识组织与周期性摘要合成
- 查询规划+混合召回+重排的四阶段 Agentic 检索流水线，回答可追溯到具体消息
- bge-m3 本地向量嵌入（经 Ollama），兼容任意 OpenAI 兼容 API 作为生成模型
- React WebUI 提供搜索问答、话题浏览、兴趣度排行与日报生成

## 适用场景

- 回顾并检索长期 QQ 群聊中分散的信息
- 还原某个事件的完整上下文与时间线
- 持续追踪兴趣话题的演化并生成日报

## 场景标签

`RAG` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L14: QQLore 以 Agentic Retrieval 为核心思路，将 LLM 的意图理解能力与向量检索的语义匹配能力结合，在消息、事件、主题三个层级上组织知识，让用户能够围绕任意兴趣点获取整合后的信息、还原事件全貌、追踪话题从产生
> L20: 查询规划、混合召回、相关性重排、上下文构建四阶段流水线。Agent 首先识别用户问题的意图类型，生成时间范围、群组范围、话题关键词等结构化约束。在召回阶段，基于 bge-m3 同时执行稠密向量检索与稀疏关键词检索，覆盖语义相近和精
> L24: 语义检索、结构化 SQL 筛选、话题追踪和摘要生成以可调用工具形式封装，Agent 在多轮对话中自主决定调用哪些工具及调用顺序。系统在每个检索步骤后评估证据充分性：当已获取的信息不足以支撑可靠结论，或不同来源存在明显冲突时，Age

## 星数曲线

```mermaid
xychart-beta
    title "Will-hxw/QQLore 星数(近 2 点)"
    x-axis ["2026-11-19", "2026-12-18"]
    y-axis "stars" 21 --> 23
    line [22, 22]
```

2026-11-19 22 → 2026-12-18 22（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-10-27 · 置信度 mid · 依据 README sha `f475fa4b1c56` · [字段定义](../../DATASET.md)*
