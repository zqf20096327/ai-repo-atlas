# MarcoPorcellato/logseq-matryca-parser

⭐ 32 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/MarcoPorcellato/logseq-matryca-parser) · 个人维护

**为 RAG 场景解析 Logseq 笔记的确定性 Python 解析器**

Python 库与 CLI，将 Logseq Markdown 图谱解析为保留父子层级的类型化 AST 与内存图谱，导出 LangChain 文档、增强块、JSON/干净 Markdown 或 Obsidian vault，并提供交互式图谱可视化与仅追加写入器。解析为只读、本地运行、零遥测；写入源 vault 需显式开启且有路径校验限制。LlamaIndex 配套包尚未发布到 PyPI。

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

- 确定性栈机解析，每个块携带 parent_id/path/left_id 的完整大纲拓扑
- 块引用 ((uuid)) 解析、属性继承合并、别名重键与反向链接
- 支持 JSON/Markdown/Obsidian vault 导出与交互式参考拓扑图
- 本地优先、零遥测，写入有符号链接与路径校验等安全限制

## 适用场景

- 把 Logseq 笔记切成保留层级结构的 RAG 上下文供 LangChain 使用
- 将 Logseq 图谱迁移或导出为 Obsidian vault
- 对本地笔记图谱做页面/引用/诊断扫描而不改动源文件
- 让 AI agent 以受控的仅追加方式写入笔记

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L26: uv pip install logseq-matryca-parser
> L41: - **Build RAG context:** export LangChain documents and enriched chunks; use
> L84: It acts as the strict **File System Driver** for your LLM OS. A deterministic

## 星数曲线

```mermaid
xychart-beta
    title "MarcoPorcellato/logseq-matryca-parser 星数(近 3 点)"
    x-axis ["2026-12-04", "2027-01-01", "2027-01-02"]
    y-axis "stars" 29 --> 32
    line [30, 31, 31]
```

2026-12-04 30 → 2027-01-02 31（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `14461c0af17d` · [字段定义](../../DATASET.md)*
