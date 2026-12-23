# carlosplanchon/betterhtmlchunking

⭐ 57 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/carlosplanchon/betterhtmlchunking) · 个人维护

**给开发者把 HTML 按 DOM 结构切成尺寸受限的语义块**

Python 库与 CLI：从原始 HTML 构建自定义 DOM 树，用 BFS 遍历并将节点组合成不超过指定长度的区域，输出 HTML 与纯文本两种形式的块，每块带 index、xpaths 等定位信息。支持按文本或 HTML 长度计量、过滤指定标签（如 script/style）、自动反转义类 JSON 存储的转义 HTML。README 指出常见做法是纯文本/token 分块，本项目保留 DOM 层级，并可与 LangChain 的文本分块组合使用。需 Python 3.11+。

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

- 基于 DOM 树分析与 BFS 的区域检测，块长可控且保留父子层级
- 双输出格式：原始 HTML 块与平行的纯文本块，块带位置 XPath
- Typer 构建的 CLI，支持 stdin 管道、JSON 输出、列出/导出全部块
- 可配置标签过滤与自动/强制的 HTML 反转义

## 适用场景

- 为 RAG 或语义检索流水线把网页 HTML 预处理成结构化块
- 需要知道每个文本片段来自文档哪个位置时用 XPath 溯源
- 清洗含 script/style 等无关元素的网页内容
- 在 shell 管道中把 HTML 批量切成 JSON/文本块再交给其他工具

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L12: A Python library for intelligently chunking HTML documents into structured, size-limited segments based on DOM tree
> L121: By contrast, **betterhtmlchunking** preserves the **HTML DOM structure**, calculating chunk boundaries based on ea

## 星数曲线

```mermaid
xychart-beta
    title "carlosplanchon/betterhtmlchunking 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 56 --> 58
    line [57, 57]
```

2026-11-24 57 → 2026-12-23 57（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `3bbf76d379c7` · [字段定义](../../DATASET.md)*
