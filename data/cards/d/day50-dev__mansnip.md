# day50-dev/mansnip

⭐ 100 · Python · MIT · 推送 2026-10-23 · [GitHub](https://github.com/day50-dev/mansnip) · [官网](https://day50.dev) · 个人维护

**向 LLM 提示注入本地 manpage 相关片段的文档检索工具**

Mansnip 是 DAY50 工具套件之一，用于解决无关文档占用上下文窗口的问题：智能检索本地系统 manpage，仅输出与查询相关的片段，以自包含可浏览的分节形式呈现，包含行号与层级上下文。提供 --llm 模式将结果注入 LLM 提示，另附带 MCP 服务器（mcp-server.py）。作者称相比整页 manpage 可减少约 98% 的 token 成本。同时也可作为 man 的命令行替代来查阅文档。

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

- 智能检索 manpage 并只输出查询相关的片段
- --llm 模式将文档片段注入 LLM 上下文窗口
- 附带 MCP 服务器（mcp-server.py）
- 输出含行号与层级上下文的可浏览分节

## 适用场景

- 让 LLM 使用本机实际安装软件的正确文档而非网络资料
- 在终端快速定位 manpage 中的内置命令或选项
- 通过 MCP 服务器向 AI 工具链提供本地文档

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L7: Intelligently put only the parts of manpages you care about into your context window:
> L31: There's also an MCP server in `mcp-server.py`.

## 星数曲线

```mermaid
xychart-beta
    title "day50-dev/mansnip 星数(近 2 点)"
    x-axis ["2026-11-01", "2026-12-04"]
    y-axis "stars" 99 --> 101
    line [100, 100]
```

2026-11-01 100 → 2026-12-04 100（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `e5bf138a4b73` · [字段定义](../../DATASET.md)*
