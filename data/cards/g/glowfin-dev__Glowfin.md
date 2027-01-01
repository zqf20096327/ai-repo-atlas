# glowfin-dev/Glowfin

⭐ 55 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/glowfin-dev/Glowfin) · [官网](https://glowfin-dev.github.io/Glowfin/) · 组织维护

**本地优先 RAG 代码问答引擎，带逐句引用核验与文档漂移检查**

面向开发者的本地代码问答工具：将磁盘上已检出的代码用 tree-sitter 解析为函数、类与符号表，四路检索加本地重排后交给语言模型生成逐句带 file:line 引用的回答，并在本地重读引用行、用本地模型标注每句是否被支持。索引、搜索、核验均在本机 CPU 运行，无需 GPU 与 PyTorch。提供 ask/chat/guide/tour/drift 等命令、MCP 服务器接入编码代理，以及可在 PR 上运行文档漂移检查的 GitHub Action。前身为 RepoLens，0.2 起改名。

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

- 逐句 file:line 引用并在本地核验（verified/partly/not supported）
- 索引、检索、重排与核验全本地 CPU 运行，无需 GPU/PyTorch
- 文档漂移检查可经 GitHub Action 在每个 PR 上运行并导出 SARIF
- 经 MCP 供 Claude Code、Cursor、VS Code 等调用

## 适用场景

- 向仓库提问并获得带出处的回答
- 新入职时用 guide/tour 快速了解陌生代码库
- CI 中检查文档与代码是否脱节
- 给编码代理接入可核验的代码搜索工具

## 场景标签

`RAG` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L7: Ask about any repository and get answers taken only from its checked-out code,
> L35: - **Answers come from your checkout, not from memory.** Glowfin searches the code you have on disk,
> L45: - **It is cheap and private.** Indexing, search and checking run on your machine. An answer is one

## 星数曲线

```mermaid
xychart-beta
    title "glowfin-dev/Glowfin 星数(近 12 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 28 --> 57
    line [30, 32, 34, 44, 47, 48, 49, 51, 52, 53, 54, 55]
```

2026-12-17 30 → 2027-01-01 55（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `bd44bd0ab16d` · [字段定义](../../DATASET.md)*
