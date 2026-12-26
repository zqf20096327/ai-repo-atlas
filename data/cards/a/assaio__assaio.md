# assaio/assaio

⭐ 38 · Go · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/assaio/assaio) · [官网](https://assaio.dev) · 组织维护

**离线 Go CLI：为工程团队观测 AI 编码工具使用与成本估算**

单个 Go 二进制（内嵌 SQLite）的离线优先 CLI，读取 Claude Code、Codex CLI、Gemini CLI、GitHub Copilot CLI、Cline、Antigravity CLI 的本地日志，输出使用广度、API 等价成本估算与有界本地 PR/评审/CI 证据；不采集提示词、响应或代码，不做个人排行。提供 dashboard（离线 HTML 报告）、evidence、digest、doctor 等子命令，可选自托管 team 模式聚合用量（MVP 状态），支持任意语言的解析器/指标/规则插件扩展。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单二进制内嵌 SQLite，离线分析路径不发起网络请求
- 读取 6 种 AI 编码工具本地日志，成本为 LiteLLM 价格快照的 API 等价估算
- evidence 命令输出 session→commit 候选，标注 matched/ambiguous/unmatched
- 插件协议支持任意语言扩展解析器、指标与规则

## 适用场景

- 跨工具统计团队实际使用过哪些 AI 编码工具与项目
- 在统一口径下比较各工具的估算成本并暴露未计价用量
- 选点调查前查看本地 PR/评审/CI 证据
- 以不建员工排行榜的方式试点工程效能改进

## 场景标签

 · 领域:开发者工具/工程效能分析

## 证据(README 行号)

> L5: assaio is an open-source, offline-first Go CLI (`assaio-agent`) with embedded SQLite for Claude
> L21: Use vendor dashboards for plan limits and vendor administration. `assaio` gives a local view across
> L158: ## Supported AI coding tools

## 星数曲线

```mermaid
xychart-beta
    title "assaio/assaio 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-20", "2026-12-26"]
    y-axis "stars" 37 --> 40
    line [39, 38, 38]
```

2026-11-27 39 → 2026-12-26 38（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `481e2ada8110` · [字段定义](../../DATASET.md)*
