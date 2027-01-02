# glowfin-dev/Glowfin

⭐ 56 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/glowfin-dev/Glowfin) · [官网](https://glowfin-dev.github.io/Glowfin/) · 组织维护

**本地优先 RAG 代码问答工具：逐句引用核验并揪出漂移文档**

面向开发者的代码库问答引擎：对本地 checkout 建索引（tree-sitter 解析 + 符号表），四路混合检索后由语言模型基于编号摘录生成带 file:line 引用的答案，再用本地模型逐句核验引用是否支持。除一次模型调用外全部在本地 CPU 运行，无需 GPU 与 PyTorch；支持通过 MCP 接入编码代理，GitHub Action 可在 PR 上运行文档漂移检查。安装方式为 pipx/pip/uv。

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

- 每句答案带 file:line 引用并由本地模型核验（verified/partly/not supported）
- 文档漂移检测可经 GitHub Action 在每个 PR 上运行并导出 SARIF
- 支持 25 种编程语言按语法树切分，索引与检索全本地
- 通过 glowfin mcp 向 Claude Code、Cursor 等客户端提供工具

## 适用场景

- 接手陌生代码库时生成带引用的整体导览
- 在 PR 流程中自动发现与代码不一致的文档
- 核验文档、评审或 AI 回答中的代码事实声明
- 让编码代理通过 MCP 查询本仓库代码

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L35: - **Answers come from your checkout, not from memory.** Glowfin searches the code you have on disk,
> L88: your checkout ─► index ─► search ─► language model ─► check ─► answer with citations
> L96:  names and by exact text. Two local reranking models put the code that answers it first, and the

## 星数曲线

```mermaid
xychart-beta
    title "glowfin-dev/Glowfin 星数(近 13 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 28 --> 57
    line [30, 32, 34, 44, 47, 48, 49, 51, 52, 53, 54, 55, 55]
```

2026-12-17 30 → 2027-01-02 55（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `1789af7eeee9` · [字段定义](../../DATASET.md)*
