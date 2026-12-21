# chunkhound/chunkhound

⭐ 1,477 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/chunkhound/chunkhound) · [官网](https://chunkhound.ai) · 组织维护

**本地优先的代码库研究引擎：为 AI agent 提供带引用的代码理解**

将当前代码、git 历史、渲染网页与 PDF 文档接入同一个本地索引引擎，通过 CLI 或 MCP 向 AI agent 返回带引用的研究结论。核心机制：Tree-sitter 结构化索引 + 精确（regex）与语义检索组合 + 引用式综合回答，数据库本地存储（DuckDB）。regex 搜索无需任何 API key；语义搜索需嵌入提供方；深度研究需 LLM 与支持重排的嵌入提供方。以 uv 安装，MIT 许可，无平台许可或按席收费。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个引擎覆盖当前代码、git 历史与外部网页/PDF 证据
- regex 搜索零 API key 即可运行，可选本地嵌入/LLM 实现零代码外发
- 通过 MCP over stdio/HTTP 向外部 agent 暴露同一研究引擎
- Tree-sitter 支持 Python/JS/TS/Java/Go/Rust/C++ 等多语言索引

## 适用场景

- 编辑前让 agent 先对大型仓库做有出处的架构调研
- 总结大型 PR 或 release 的行为变化供评审
- 本地或安全敏感环境下做代码语义检索与缺陷溯源

## 场景标签

`RAG` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L21:  Connect code, git history, rendered web pages, and technical documents through one local-first engine that returns
> L69: Use ChunkHound directly from the CLI or expose the same local research engine to higher-level AI agents through MCP
> L141: Index once, ask a real architecture question, and get a grounded answer with citations. Regex search works without

## 星数曲线

```mermaid
xychart-beta
    title "chunkhound/chunkhound 星数(近 17 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 1462 --> 1478
    line [1464, 1463, 1465, 1466, 1465, 1467, 1469, 1468, 1469, 1470, 1471, 1472, 1474, 1475, 1476, 1477, 1477]
```

2026-11-22 1,464 → 2026-12-21 1,477（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `9a66c588720e` · [字段定义](../../DATASET.md)*
