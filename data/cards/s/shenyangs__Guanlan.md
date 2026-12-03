# shenyangs/Guanlan

⭐ 57 · Python · MIT · 推送 2026-11-03 · [GitHub](https://github.com/shenyangs/Guanlan) · [官网](https://Guanlan.xin) · 个人维护 · 中文 README

**给 AI Agent 用的中文互联网研究、阅读与信源路由 CLI**

面向 AI Agent 的中文互联网研究 CLI 工具（Alpha 阶段）：提供中文网页搜索与去重排序、按内容类型路由信源（官方/党央媒/社区/垂类媒体/RSS）、网页转 Markdown 阅读（公众号专项抽取）、热榜观察、股票财经结构化入口，并输出可追溯的证据包（evidence_bundle_v1、本地归档快照、段落偏移）。支持 MCP profile 与本地持久化研究任务（暂停/恢复/审计）。默认只读、不读取 Cookie 与登录态，高风险平台能力标记为 opt-in/experimental。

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

- 信源路由：按政策/口碑/技术/产业分派到对应信源类型
- 证据包与来源链：research --format json 返回 evidence_bundle_v1，Archive 保留不可变快照
- 可恢复研究任务：case 持久化状态，支持暂停/恢复/取消/审计
- 默认只读边界：不读 Cookie/登录态，不自动发帖互动

## 适用场景

- 让 Agent 研究中文政策、产业、技术话题并拿到带来源的证据
- 观察中文互联网热榜与 RSS 动态作为研究线索
- 归档网页并比较不同时点的快照差异
- 把长时研究固化为可暂停恢复的本地任务

## 场景标签

`科研工具` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L5:  临流观势，循源取义。观澜是面向 AI Agent 的中文互联网研究工具：会路由信源、阅读网页、观察热榜、整理证据。
> L29: 观澜不是“又一个搜索 CLI”，而是给 AI Agent 用的中文互联网研究底座：它会先判断该去哪里找，再把网页、热榜、RSS、官方源、垂类媒体和社区样本整理成可追溯的证据上下文。

## 星数曲线

```mermaid
xychart-beta
    title "shenyangs/Guanlan 星数(近 4 点)"
    x-axis ["2026-10-31", "2026-11-06", "2026-11-08", "2026-12-03"]
    y-axis "stars" 54 --> 58
    line [57, 55, 57, 57]
```

2026-10-31 57 → 2026-12-03 57（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `fd441d365031` · [字段定义](../../DATASET.md)*
