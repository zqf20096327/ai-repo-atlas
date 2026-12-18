# shenyangs/Guanlan

⭐ 53 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/shenyangs/Guanlan) · [官网](https://Guanlan.xin) · 个人维护 · 中文 README

**给 AI Agent 用的中文互联网研究 CLI：搜索、读页、看热榜、整理证据**

一个 CLI-first 的 Python 工具，面向 AI Agent 提供中文互联网研究流程：中文网页搜索与去重排序、按场景路由信源（官方/央媒/社区/RSS/垂类媒体）、网页转 Markdown 阅读、热榜观察、股票财经结构化入口，以及可追溯的证据包输出（evidence_bundle_v1、Archive 快照、段落偏移）。支持 Research Case 持久化任务的暂停/恢复，watch 命令把一次性查询固化为长期意图雷达。提供 MCP profile 与本地归档，声明默认只读、低扰、明源的安全边界，当前为 Alpha 阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 信源路由：政策走官方与央媒、口碑走社区样本、技术走开发者与 RSS
- 网页转 Markdown 阅读，公众号文章公开专项抽取并带质量与 trace 信息
- 证据包输出 evidence_bundle_v1 与 Archive 不可变快照、可回查段落偏移
- case 本地研究任务持久化，支持暂停、恢复、取消与审计

## 适用场景

- 让 Agent 核查某政策或产品页的原文与变化基线
- 让 Agent 观察今天中文互联网热榜在涌动什么
- 把长周期研究固化为可恢复的本地研究任务
- 查股票行情、指数、基金净值与资金流等结构化入口

## 场景标签

`科研工具` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L5:  临流观势，循源取义。观澜是面向 AI Agent 的中文互联网研究工具：会路由信源、阅读网页、观察热榜、整理证据。
> L29: 观澜不是“又一个搜索 CLI”，而是给 AI Agent 用的中文互联网研究底座：它会先判断该去哪里找，再把网页、热榜、RSS、官方源、垂类媒体和社区样本整理成可追溯的证据上下文。
> L49: 8. **可恢复研究任务**：`case` 把长研究固化为本地 Research Case，支持持久化状态、暂停、恢复、取消、过期和审计；MCP `tasks` profile 同步提供 Resources/Tasks。

## 星数曲线

```mermaid
xychart-beta
    title "shenyangs/Guanlan 星数(近 3 点)"
    x-axis ["2026-11-19", "2026-12-16", "2026-12-18"]
    y-axis "stars" 52 --> 58
    line [57, 53, 53]
```

2026-11-19 57 → 2026-12-18 53（-4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `9dce237b9b99` · [字段定义](../../DATASET.md)*
