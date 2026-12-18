# taishan666/MaxKB4j

⭐ 149 · Java · GPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/taishan666/MaxKB4j) · [官网](http://tarzan.blog.csdn.net/) · 个人维护 · 中文 README

**面向 Java 团队的开箱即用 RAG 与 LLM 工作流平台**

基于 Java 21 + Spring Boot 3（虚拟线程）与 LangChain4j 开发的 LLMOps 平台，提供知识库问答（文档解析→分块→向量化→混合检索→Reranker 重排）、可视化工作流编排（30+ 节点类型）、多 Agent 协作、Cron/Webhook 触发器及多模态检索（图文融合向量、ASR/TTS/OCR）。模型接入不限定厂商，可接本地模型与多家公有模型 API。面向需要搭建企业知识库、智能客服、数据分析应用的 Java 团队；Web 控制台以预构建资源分发，源码不在仓库内。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 知识库 RAG 管线：分块、向量化、混合检索、Reranker 重排、可溯源回答
- 可视化工作流编排，30+ 节点类型（条件分支、循环、NL2SQL、MCP 等）
- 多 Agent 协作与共享内存总线，任务分解/分发/聚合
- 模型无关：支持 Ollama 等本地模型及多家公有模型 API

## 适用场景

- 搭建企业内部知识库问答与智能客服
- 用低代码工作流编排复杂业务流程
- 接入本地私有模型构建私有化 LLM 应用
- 文档图文混合检索与数据分析 Agent

## 场景标签

`RAG` `文档问答` `工作流自动化` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L6:  An out-of-the-box, model-agnostic RAG + LLM workflow engine built on Java 21 + Spring Boot 3 (Virtual Threads)
> L39: |⚙️ Visual Workflow|Low-code orchestration with 30+ node types: conditional branches, loops, variable aggregation, 
> L42: |🌐 Model-Agnostic|Private models via Ollama / Xorbits Inference / LocalAI; public models: Qwen, DeepSeek, Doubao, H

## 星数曲线

```mermaid
xychart-beta
    title "taishan666/MaxKB4j 星数(近 8 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-04", "2026-12-17", "2026-12-18"]
    y-axis "stars" 142 --> 150
    line [143, 144, 145, 146, 147, 148, 149, 149]
```

2026-11-19 143 → 2026-12-18 149（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `1937f888aff0` · [字段定义](../../DATASET.md)*
