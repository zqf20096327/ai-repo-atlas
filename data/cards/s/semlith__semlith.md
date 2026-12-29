# semlith/semlith

⭐ 15 · Rust · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/semlith/semlith) · [官网](https://semlith.com) · 个人维护

**为 AI Agent 提供本地代码与文档搜索的 MCP 索引服务**

单一二进制的本地检索工具：为代码仓库、PDF、Office 文档、notebook 和 Markdown 建立向量与关键词混合索引，并在同一遍扫描中构建代码调用图（定义、调用、导入边，覆盖 46 种语言）。通过 MCP server 向 Agent 客户端提供 16 个检索工具，文件保存时由守护进程自动重嵌入，查询无需 API key 与网络。本地搜索索引以服务形式供 Agent 接入，部署途径为官方安装脚本、cargo install 或发布归档；要求 64 位平台，Linux 需 glibc 2.34+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 混合检索：向量索引与关键词索引（FTS5）融合排序
- 代码图：调用、导入、re-export 边并标注支持程度，46 种语言
- MCP server 默认列出 8 个工具、共 16 个，支持 4 个 MCP 协议版本
- 本地优先：查询无 API key 无网络，--airgap 拒绝所有出站请求

## 适用场景

- 让 Agent 在大型代码库中定位回答问题所需的代码片段
- 为 Agent 索引 PDF/Word 等文档以供检索问答
- 查询函数调用关系与变更影响范围

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L6: **Local search over your code and documents for AI agents.**
> L43: - **Made for agents.** An MCP server with eight tools listed by default and
> L167: `semlith mcp` serves MCP over stdio, and the daemon serves the same tools over

## 星数曲线

```mermaid
xychart-beta
    title "semlith/semlith 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-25", "2026-12-29"]
    y-axis "stars" 12 --> 16
    line [13, 14, 15, 15]
```

2026-11-30 13 → 2026-12-29 15（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `8206d365ca95` · [字段定义](../../DATASET.md)*
