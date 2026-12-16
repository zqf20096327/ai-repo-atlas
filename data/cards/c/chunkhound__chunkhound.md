# chunkhound/chunkhound

⭐ 1,474 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/chunkhound/chunkhound) · [官网](https://chunkhound.ai) · 组织维护

**本地优先的代码研究引擎，为 AI 代理提供带引证的代码检索**

连接代码、git 历史、渲染网页与 PDF 文档的本地检索引擎，通过 CLI 或 MCP（stdio/HTTP）将带引证的研究结果交付给 AI 代理。核心机制：Tree-sitter 多语言结构索引 + 精确与语义检索结合，git diff 研究有硬性上限。数据库存储在本地，MIT 许可，无托管平台或按席位收费；regex 搜索无需任何 API key，语义/深度研究需嵌入与 LLM 提供商。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Tree-sitter 支持多语言结构索引（Python/JS/TS/Java/Go/Rust/C/C++ 等）
- 通过 MCP over stdio/HTTP 将本地研究引擎暴露给 AI 代理
- git 历史检索：按提交数/哈希/标签/分支/范围查询
- 可选本地嵌入/重排/LLM 提供商实现零代码外传

## 适用场景

- 在编辑大仓库前让代理理解认证等架构问题
- 总结大型 PR 或版本的变更行为供评审
- 排查 bug 时引入外部文档约束
- 安全敏感环境的本地化代码问答

## 场景标签

`RAG` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L21:  Connect code, git history, rendered web pages, and technical documents through one local-first engine that returns
> L69: Use ChunkHound directly from the CLI or expose the same local research engine to higher-level AI agents through MCP

## 星数曲线

```mermaid
xychart-beta
    title "chunkhound/chunkhound 星数(近 16 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 1461 --> 1475
    line [1462, 1463, 1464, 1463, 1465, 1466, 1465, 1467, 1469, 1468, 1469, 1470, 1471, 1472, 1474, 1474]
```

2026-11-17 1,462 → 2026-12-16 1,474（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `7bd0148207eb` · [字段定义](../../DATASET.md)*
