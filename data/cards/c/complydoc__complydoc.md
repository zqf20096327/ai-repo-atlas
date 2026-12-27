# complydoc/complydoc

⭐ 52 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/complydoc/complydoc) · [官网](complydoc.io) · 组织维护

**文档加载的安全与观测层：遮蔽标识符并追踪每步摄取**

以 cd.load 为核心的文档加载工具：按页选择读取器、遮蔽个人与金融标识符、移除模型可见但阅读器不可见的隐藏指令，并给出可用性判定。提供 viewer 界面逐层展示 LangChain 摄取管线中每个 loader、splitter、向量库调用的耗时、成本与传递的标识符；通过 MCP server 接入 Claude、Cursor、VS Code 等客户端；含 GitHub Action 用于 CI 检查。全程本地运行、阻断出站连接，PII 检测依赖两个可选 Veil 模型。MIT 许可，PyPI 分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- cd.load：最便宜读取器路由 + PII 遮蔽 + 隐藏指令移除
- 摄取管线逐步追踪：时间、成本、标识符流向可视化
- MCP server 形式接入 Claude/Cursor/VS Code 等客户端
- GitHub Action 与 finance/legal/hr 预置策略做 CI 检查

## 适用场景

- RAG 摄入前清理合同、财报等含敏感信息的文档
- 对比多个文档 loader 在同一页面上的读取差异
- 在 CI 中阻止含未处理标识符的文档进入知识库
- 为本地助手客户端提供已脱敏的文档读取通道

## 场景标签

`RAG` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L14: `cd.load()` is the load step for AI: it reads each page of a document with the cheapest
> L33: says so. It works beside LangChain, LlamaIndex, Unstructured, Haystack, Docling, LlamaParse,

## 星数曲线

```mermaid
xychart-beta
    title "complydoc/complydoc 星数(近 13 点)"
    x-axis ["2026-11-28", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27"]
    y-axis "stars" 6 --> 56
    line [10, 11, 12, 14, 23, 28, 34, 40, 47, 49, 51, 52, 52]
```

2026-11-28 10 → 2026-12-27 52（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `90aa350353c2` · [字段定义](../../DATASET.md)*
