# complydoc/complydoc

⭐ 40 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/complydoc/complydoc) · [官网](complydoc.io) · 组织维护

**面向 RAG 开发者的文档加载清洗与摄取链路审计工具**

complydoc 提供文档安全加载（cd.load）：按页选择成本最低的读取器、掩码个人与财务标识符、移除模型可见而阅读器不可见的隐藏文本，并给出安全判定。可与 LangChain、LlamaIndex、Unstructured、Haystack、Docling 等加载器配合使用；提供 UI 查看器展示每步加载/切分/嵌入的时间、成本与标识符流向；内置 MCP 服务器供 Claude、Cursor 等 AI 编码客户端安全读取文档；提供 GitHub Action 与 finance/legal/hr 预置策略用于 CI。全部本地运行，阻断出站连接。基准仅覆盖 ParseBench 2，图表占比低的文档收益较小。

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

- cd.load：每页选最低成本读取器并掩码 PII/财务标识符
- 检测并移除面向模型的隐藏指令文本
- MCP 服务器形式，可被 Claude/Cursor/VS Code 等客户端调用
- 摄取链路观测 UI：各加载器并排对比与逐步时间/成本追踪

## 适用场景

- 构建 RAG 管线时清洗并审计文档摄取过程
- 让 AI 编码客户端安全读取含个人信息的本地文档
- 在 CI 中对文档目录执行隐私策略检查

## 场景标签

`RAG` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L14: `cd.load()` is the load step for AI: it reads each page of a document with the cheapest
> L68: `complydoc mcp` lets any MCP client, such as Claude, Cursor, VS Code (Copilot),

## 星数曲线

```mermaid
xychart-beta
    title "complydoc/complydoc 星数(近 10 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 7 --> 43
    line [11, 10, 11, 12, 14, 23, 28, 34, 40, 40]
```

2026-11-22 11 → 2026-12-21 40（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `bb73140f05ae` · [字段定义](../../DATASET.md)*
