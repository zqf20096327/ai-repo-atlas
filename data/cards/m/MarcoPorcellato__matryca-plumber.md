# MarcoPorcellato/matryca-plumber

⭐ 104 · Python · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/MarcoPorcellato/matryca-plumber) · 个人维护

**为人类与 agent 提供共享的本地 Logseq 笔记图安全访问层**

面向 Logseq OG 图的本地守护进程：后台做语义索引与链接清理，通过 CLI 与 MCP 向 agent 暴露结构化的图操作接口，写入时以 Markdown 为权威并采用乐观并发控制拒绝过期更新。v2.0.0 默认启用外部 Shadow DB 加速 FTS5 与子树读取，不可用时回退到 Markdown BM25；支持只读模式，无需云端 API key。安装依赖 Python 3.12+ 与 Logseq OG 图。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLI 与 MCP 暴露结构化图操作，替代 agent 直接改文件
- Markdown 为权威存储，OCC 与页面锁拒绝过期写入
- 默认外部 Shadow DB 加速读取，不可用时回退 BM25
- 本地运行，无需云端 API key

## 适用场景

- 让 AI agent 安全读写我的 Logseq 笔记而不破坏文件
- 本地后台持续维护笔记图的链接与索引
- 在只读模式下让 agent 利用缓存加速检索

## 场景标签

`知识库管理` `知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L87: **Local-first human/agentic memory inspired from Logseq OG and maintenance for Logseq.**
> L234: |**Safe agent access**|CLI and MCP expose structured graph operations instead of ad hoc file edits.|
> L238: |**Local-first operation**|The graph stays on disk; local inference works without a cloud API key.|

## 星数曲线

```mermaid
xychart-beta
    title "MarcoPorcellato/matryca-plumber 星数(近 6 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-08", "2026-11-15", "2026-12-03", "2026-12-04"]
    y-axis "stars" 99 --> 105
    line [101, 100, 102, 103, 104, 104]
```

2026-11-01 101 → 2026-12-04 104（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `1697132f3acc` · [字段定义](../../DATASET.md)*
