# gmickel/gno

⭐ 117 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/gmickel/gno) · [官网](https://www.gno.sh) · 个人维护

**本地知识库检索引擎：混合搜索、带引用回答、接入 AI 客户端**

运行在本机的知识索引引擎，覆盖 Markdown、PDF、Office 文档、源码及邮件/日历/转录导出，提供 BM25、向量与混合检索，检索过程可解释。支持自然语言提问并给出带源文引用的回答，答案可做逐声明校验、支持不足时拒答。通过 CLI、Web UI、REST API、TypeScript SDK、MCP server 与 daemon 六种接口访问同一索引，并可一键安装到十个 agent 客户端。提供 Context Capsules 证据包、egress 策略与本地/局域/远程边界控制。安装需 Bun >=1.4.1，macOS 向量检索需 Homebrew SQLite。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- BM25、向量、混合三种检索，融合重排且过程可解释
- gno ask --verify 逐声明校验，支持率不足 100% 时拒答
- Context Capsules 编译单次可读的证据包，附未找到清单
- 按集合设置 local_only/lan/remote 出口策略并 fail-closed

## 适用场景

- 让编码 agent 在不上传文档的前提下获得本地知识记忆
- 把分散在 Markdown、PDF、Office 文件中的资料统一检索
- 事后追溯结论由哪些原文段落支撑

## 场景标签

`RAG` `语义搜索` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L5: A local knowledge engine for your notes, code, PDFs, and Office docs. Hybrid search, a browsable workspace with grap
> L35: **Answers with citations.** Ask a question in natural language and get an answer built from your own documents, wit
> L37: **Six interfaces on one index.** A fast CLI, a web UI, a REST API, a TypeScript SDK, an MCP server, and a headless 

## 星数曲线

```mermaid
xychart-beta
    title "gmickel/gno 星数(近 2 点)"
    x-axis ["2026-11-18", "2026-12-17"]
    y-axis "stars" 116 --> 118
    line [117, 117]
```

2026-11-18 117 → 2026-12-17 117（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `1da1f49f1d3e` · [字段定义](../../DATASET.md)*
