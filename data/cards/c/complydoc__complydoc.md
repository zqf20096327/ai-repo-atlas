# complydoc/complydoc

⭐ 73 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/complydoc/complydoc) · [官网](complydoc.io) · 组织维护

**给 AI 应用做安全文档加载：脱敏、去隐藏指令、选最省读取器**

complydoc 提供 cd.load() 作为面向 AI 的文档加载步骤：按页选择成本最低的可用读取器，掩码个人与财务标识符，移除人眼不可见但模型可读的隐藏文本，并给出安全判定；全程本机运行且阻断外连。它可与 LangChain、LlamaIndex、Unstructured、Haystack、Docling 等配合使用，另带 MCP server 供 Claude、Cursor 等客户端接入，viewer UI 展示各加载步骤的时间、成本与标识符流转，并提供 CI 检查与 finance/legal/hr 预置策略。限制：路由基于 ParseBench 2 训练评分，图表少的文档收益较低。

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

- cd.load()：按页路由九个读取器，掩码个人/财务标识符并移除针对模型的隐藏指令
- cd.observe() 记录 ingestion 每步的设置、时间、token 与成本，viewer 并排对比
- MCP server 以掩码形式向 Claude/Cursor/VS Code 等客户端开放文档读取
- complydoc check 支持 CI 中按策略检查文档文件夹，含 finance/legal/hr 预置

## 适用场景

- RAG 摄取前清洗文档：脱敏 PII 并剔除隐藏注入文本
- 对比多个 loader/splitter 的读取结果、耗时与成本
- 通过 MCP 让助手读取含敏感信息的本地文档
- 在 CI 中对文档仓库执行合规策略检查

## 场景标签

`RAG` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L12:  The complydoc viewer: a LangChain ingestion pipeline traced step by step, each loader, splitter, vector store and 
> L33: says so. It works beside LangChain, LlamaIndex, Unstructured, Haystack, Docling, LlamaParse,

## 星数曲线

```mermaid
xychart-beta
    title "complydoc/complydoc 星数(近 16 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 4 --> 79
    line [10, 11, 12, 14, 23, 28, 34, 40, 47, 49, 51, 52, 56, 58, 64, 73]
```

2026-12-03 10 → 2027-01-01 73（+63）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `cbbb56b3485a` · [字段定义](../../DATASET.md)*
