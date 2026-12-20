# raintree-technology/docpull

⭐ 30 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/raintree-technology/docpull) · [官网](https://raintree.technology/portfolio#docpull) · 组织维护

**给 AI agent 抓取并锁定网页证据、追踪引用变更的本地工具**

DocPull 将任意公开网页源（文档站、定价页、changelog、GitHub 仓库、npm/PyPI 包、论文、PDF 等）抓取到本地，生成带哈希与稳定 ID 的 lockfile，供 agent 从锁定副本中查询带精确来源区间的片段；当上游页面变化导致已保存引用过期或矛盾时通过 impact 命令报告。提供 CLI、Python SDK、TypeScript SDK 与 MCP server，全部获取、索引与查询在本地运行，无需账号或付费 API。默认路径不处理复杂交互式浏览器流程、CAPTCHA 或需登录的面板。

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

- 抓取并锁定网页源，生成含哈希、manifest 与 lockfile 的可复现上下文
- impact 命令标记引用为 valid/stale/contradicted/broken
- MCP server 暴露 query/impact/read/fetch 等工具集（core/project/packs/all）
- ci 命令检查新鲜度、引用覆盖与权限门禁，GitHub Action 在 PR 上运行

## 适用场景

- 为依赖实时网页的 agent 锁定可复现的引用证据
- 在 PR 中自动检测被引用内容是否被上游修改
- 给 Claude Code/Cursor 等本地 agent 客户端接入文档查询工具

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L7: **Web context for AI agents.** DocPull fetches any public web source, locks exactly
> L53: Install the MCP extra and register the stdio server with the core toolset, which
> L155: |MCP server|Give local agent clients source tools|MCP server|

## 星数曲线

```mermaid
xychart-beta
    title "raintree-technology/docpull 星数(近 3 点)"
    x-axis ["2026-11-21", "2026-11-26", "2026-12-20"]
    y-axis "stars" 28 --> 31
    line [29, 30, 30]
```

2026-11-21 29 → 2026-12-20 30（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `78cc1572cac7` · [字段定义](../../DATASET.md)*
