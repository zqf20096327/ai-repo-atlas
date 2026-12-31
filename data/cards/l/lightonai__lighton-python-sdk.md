# lightonai/lighton-python-sdk

⭐ 15 · Python · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/lightonai/lighton-python-sdk) · [官网](https://lighton.ai) · 组织维护

**面向开发者的 LightOn RAG 检索 API 的 Python SDK**

封装 LightOn 云端检索基础设施 API 的 Python SDK，围绕四个核心动词组织：ask（检索增强问答，返回答案与来源）、search（混合语义+词法检索，返回带分数的片段）、parse（文档转 Markdown）、extract（按 schema 抽取结构化字段）。文档通过 Workspace 摄入即索引，SDK 内置请求限速（默认 1000 请求/分钟）与 429 冷却处理，支持异步作业与轮询、SSE 流式输出、pydantic/JSON-Schema 结构化输出。使用需在 console.lighton.ai 注册获取 API key，按 `uv add lighton-sdk` 安装。维护者声明代码由 AI 辅助实现但设计、评审与 QA 由人工把关。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ask/search/parse/extract 四个核心动作覆盖 RAG 问答、检索、解析、抽取
- 内置每分钟请求数限速与 429 冷却，默认 1000 请求/分钟
- SSE 流式输出，sources 与 token 事件分离，可与 schema= 组合
- pydantic 或 JSON-Schema 约束结构化输出，parse 支持 grounding 布局信息

## 适用场景

- 对自有文档语料构建带来源引用的问答
- 把混合检索结果接入自己的下游 LLM 管线
- 批量将 PDF/Office 文档解析为逐页 Markdown
- 从发票等文档按 schema 抽取类型化字段

## 场景标签

`RAG` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L8: Seamlessly integrate state-of-the-art RAG directly into your software.
> L11: LightOn is a 🇪🇺 European AI lab building industrial-grade retrieval infrastructure: index your
> L14: This SDK wraps the LightOn API. Create an account and get an API key on console.lighton.ai 🚀

## 星数曲线

```mermaid
xychart-beta
    title "lightonai/lighton-python-sdk 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-02 15 → 2026-12-31 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `010092c12ece` · [字段定义](../../DATASET.md)*
