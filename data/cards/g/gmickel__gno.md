# gmickel/gno

⭐ 117 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/gmickel/gno) · [官网](https://www.gno.sh) · 个人维护

**本地知识库检索引擎：混合搜索+可验证引用答案**

面向个人笔记、代码、PDF、Office 文档的本地知识引擎：建立统一索引，提供关键词（BM25）、语义（向量）与混合检索，自然语言提问可返回带出处引用的答案，`gno ask --verify` 对答案逐条声明分类并在支持率不足时拒答。通过 CLI、Web UI、REST API、TypeScript SDK、MCP server、daemon 六种接口访问同一索引，可一键安装到十个 agent 客户端。默认嵌入模型为 Qwen3-Embedding-0.6B-GGUF，全部运行在本地，MIT 许可，无遥测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- BM25+向量+混合检索，融合、重排并可解释
- Context Capsules：带全局 token 预算与未找到清单的证据包
- --verify 模式对答案逐声明核验，低于 100% 支持则拒答
- 按集合的 local_only/lan/remote 出口策略，fail-closed 继承

## 适用场景

- 为编码 agent 提供不外发文档的本地第二大脑
- 跨 Markdown/PDF/邮件导出统一搜索个人知识库
- 事后举证某结论依赖的原始字节出处

## 场景标签

`知识库管理` `RAG` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L5: A local knowledge engine for your notes, code, PDFs, and Office docs. Hybrid search, a browsable workspace with grap
> L37: **Six interfaces on one index.** A fast CLI, a web UI, a REST API, a TypeScript SDK, an MCP server, and a headless 
> L228: ### Connect to AI Agents

## 星数曲线

```mermaid
xychart-beta
    title "gmickel/gno 星数(近 2 点)"
    x-axis ["2026-11-20", "2026-12-19"]
    y-axis "stars" 116 --> 118
    line [117, 117]
```

2026-11-20 117 → 2026-12-19 117（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `4d1cb9d034c3` · [字段定义](../../DATASET.md)*
