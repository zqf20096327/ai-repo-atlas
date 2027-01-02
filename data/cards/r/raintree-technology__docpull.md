# raintree-technology/docpull

⭐ 30 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/raintree-technology/docpull) · [官网](https://raintree.technology/portfolio#docpull) · 组织维护

**为 AI agent 抓取并锁定网页上下文的 CLI/SDK/MCP 工具**

DocPull 抓取公开网页源（文档站、定价页、changelog、feed、仓库、包、论文、PDF），生成带哈希与稳定 ID 的锁文件，供 agent 从锁定副本中引用带精确来源区间的片段，并在上游页面变更时用 impact 命令标记已保存引用的失效状态。抓取、抽取、索引、diff、查询均在本地运行，无需账号或付费 API。支持 CI 门禁检查引用覆盖与新鲜度，提供预构建 pack 注册表与签名校验。限制：默认路径不支持交互式浏览器工作流、CAPTCHA 或私有面板。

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

- 锁定抓取副本并生成 context.lock.json，支持复现 agent 上下文
- impact 命令将保存的引用标记为 valid/stale/contradicted/broken
- 提供 MCP server（stdio 与 HTTP）及 Claude Code/Codex/Cursor 技能安装
- GitHub Action 在 PR 上运行 docpull ci 并在硬门禁失败时退出非零

## 适用场景

- agent 回答依赖在线网页时追踪其实际使用的页面来源
- 上游文档变更后检测哪些已引用内容失效
- 在 CI 中校验引用覆盖与上下文包质量

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L7: **Web context for AI agents.** DocPull fetches any public web source, locks exactly
> L53: Install the MCP extra and register the stdio server with the core toolset, which
> L155: |MCP server|Give local agent clients source tools|MCP server|

## 星数曲线

```mermaid
xychart-beta
    title "raintree-technology/docpull 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 29 --> 31
    line [30, 30]
```

2026-12-04 30 → 2027-01-02 30（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `f4ec262bb805` · [字段定义](../../DATASET.md)*
