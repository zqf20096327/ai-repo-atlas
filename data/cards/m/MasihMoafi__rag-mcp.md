# MasihMoafi/rag-mcp

⭐ 10 · Jupyter Notebook · MIT · 推送 2026-12-14 · [GitHub](https://github.com/MasihMoafi/rag-mcp) · [官网](https://masihmoafi.com/projects/rag-mcp) · 个人维护

**给编码 agent 提供本地文件检索与问答的 MCP 服务器**

定位为作用域受限的混合检索 CLI 与 MCP 服务器：BM25 关键词检索开箱即用，无需账号与密钥，问题直接返回匹配片段；可选步骤追加向量语义检索（Ollama、本地 CPU 模型或 OpenRouter 等）与生成式书面回答（Codex 登录或 OpenRouter key）。托管管线为 BM25+Qwen3 嵌入、RRF 融合 50 候选、Cohere 重排取 5、DeepSeek 合成答案。源文件与索引留在本地，Linux 验证，处于 Beta 阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- BM25 关键词检索默认开启，无需账号与 API key
- 混合检索管线：BM25+密集检索经 RRF 融合后重排
- stdio MCP 服务器，任何 MCP 客户端可注册 rag mcp
- 检索作用域限定：必须显式指定文件、窄目录或保存的 workspace

## 适用场景

- 让 Claude Code、Codex 等编码 agent 检索本地文档而不占用上下文
- 终端里直接以自然语言查询项目文档
- 无 key 的离线环境用纯 BM25 做文档搜索

## 场景标签

`RAG` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L2: type: scoped hybrid-RAG CLI and MCP server for agents and document workflows
> L170: `rag-mcp` is an answer-producing hybrid RAG CLI and MCP server. Point it at an
> L184: `rag-mcp` moves retrieval and answer synthesis behind one scoped tool call so the

## 星数曲线

```mermaid
xychart-beta
    title "MasihMoafi/rag-mcp 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-25"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-23 10 → 2026-12-25 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `3a87025f855c` · [字段定义](../../DATASET.md)*
