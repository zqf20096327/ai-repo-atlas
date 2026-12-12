# gjy2033910023/tkb-agentic-rag

⭐ 4 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/gjy2033910023/tkb-agentic-rag) · 个人维护 · 中文 README

**企业知识库的端到端 Agentic RAG 参考实现**

以中望软件技术知识库（TKB）为公开示例的完整 RAG 工程实践：覆盖 Confluence 页面清洗、产品标签与向量入库，到 BM25+BGE 混合召回、RRF 融合、Cross-Encoder 精排，再到 LangGraph 多轮检索 Agent、会话记忆压缩、意图路由、安全拦截与忠实性自纠正；通过 FastAPI+React 提供 Web、CLI 与离线评测三种使用方式，内置 100 条评测问题统计 Recall@K、MRR 等指标。仓库不含知识库数据，问答前须自行拉取页面入库。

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

- LangGraph Agent 编排的多轮检索，证据不足时自动改写查询（默认最多 5 轮）
- BM25+BGE 向量混合召回、RRF 融合、Cross-Encoder 精排，回答附来源标题与 URL
- 三级会话记忆压缩：原文、滑动窗口与 LLM 摘要自动切换
- 内置 100 条模拟问题评测 Recall@K、FullHit@K、MRR 和检索轮次

## 适用场景

- 把检索与 Agent 编排链路迁移到自己的企业知识库或个人文档库
- 搭建可登录、可保存历史会话的内部知识问答 Web 应用
- 用离线评测脚本量化验证检索召回与回答有据性

## 场景标签

`RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L3: TKB Agentic RAG 是一个以中望软件技术知识库（TKB）为公开示例的端到端 Agentic RAG 工程实践。项目不止于一个“向量检索 + 大模型回答”的 Demo，而是覆盖从 Confluence 页面清洗、产品标签与
> L5: 项目同时内置 100 条模拟用户问题，分别统计首轮/末轮 Recall@K、FullHit@K、MRR 和检索轮次，让“检索是否召回、回答是否有据、系统是否可运行”都能被量化验证；后端按 `api -> services -> ag
> L117: - 主模型 API Key（默认 DashScope / Qwen）

## 星数曲线

```mermaid
xychart-beta
    title "gjy2033910023/tkb-agentic-rag 星数(近 3 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-09 3 → 2026-12-12 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `872d020bccdb` · [字段定义](../../DATASET.md)*
