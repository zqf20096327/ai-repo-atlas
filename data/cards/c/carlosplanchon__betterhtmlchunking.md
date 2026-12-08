# carlosplanchon/betterhtmlchunking

⭐ 57 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/carlosplanchon/betterhtmlchunking) · 个人维护

**面向 LLM 处理的 HTML DOM 结构化分块 Python 库**

从原始 HTML 构建 DOM 树，通过 BFS 遍历将文档切分为不超过指定长度限制的语义块，同时保留父子层级关系；输出 HTML 与纯文本双格式分块，每个分块带有位置 XPath 标注来源。支持按文本或 HTML 长度计算分块大小、过滤指定标签（如 script/style）、处理转义 HTML 与乱码修复。以 Python 库和基于 Typer 的命令行工具两种形式提供，CLI 支持 stdin 管道输入与 JSON 输出。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 DOM 树分析的分块，保留文档层级与上下文
- 双输出格式：HTML 分块与对应纯文本分块，附带位置 XPath
- 分块大小可按文本长度或 HTML 长度计算，支持标签过滤
- 内置 CLI：stdin 管道输入、JSON 输出、分块清单与文件导出

## 适用场景

- 为 LLM 处理流程准备结构化的网页内容分块
- 需要保留 HTML 层级关系的网页内容抽取
- 批量将 HTML 文档拆分为大小受限的片段文件
- 通过管道与 jq 等工具对接做程序化处理

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L12: A Python library for intelligently chunking HTML documents into structured, size-limited segments based on DOM tree
> L16: This library processes HTML content to split it into semantically coherent chunks while respecting specified size c
> L126: You can even combine the two techniques if you need both **structured extraction** (via betterhtmlchunking) and **

## 星数曲线

```mermaid
xychart-beta
    title "carlosplanchon/betterhtmlchunking 星数(近 2 点)"
    x-axis ["2026-11-08", "2026-12-08"]
    y-axis "stars" 56 --> 58
    line [57, 57]
```

2026-11-08 57 → 2026-12-08 57（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `d5c132fce631` · [字段定义](../../DATASET.md)*
