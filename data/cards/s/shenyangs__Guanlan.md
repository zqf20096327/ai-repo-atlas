# shenyangs/Guanlan

⭐ 54 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/shenyangs/Guanlan) · [官网](https://Guanlan.xin) · 个人维护 · 中文 README

**给 AI Agent 用的中文互联网信源路由与网页研究 CLI**

面向 AI Agent 的中文互联网研究工具，以 CLI 和 MCP 两种方式供 Agent 调用。核心流程是先按问题类型路由信源（政策走官方/央媒、口碑走社区、技术走开发者与 RSS、产业走垂类媒体），再执行中文网页搜索、网页转 Markdown 阅读、热榜观察，输出带来源链的证据包（evidence_bundle_v1）。支持长任务的持久化、暂停恢复、本地归档快照与 standing intent 的定时触发。当前处于 Alpha 阶段，部分平台能力依赖公开页面与显式授权，默认只读、不自动发帖互动。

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

- 信源路由：按政策/口碑/技术/产业分层匹配官方、社区、RSS、垂类媒体
- 证据包输出与来源链（evidence_bundle_v1、不可变快照、段落偏移可回查）
- 长任务固化为本地 Research Case，支持持久化、暂停恢复与审计
- watch 将一次性查询固化为 standing intent，按需触发发现新线索

## 适用场景

- 让 Agent 检索中文互联网并整理可追溯的证据上下文
- 核对开源项目发布说明、原文价格与名单的变化
- 观察中文互联网热榜与 RSS 的当日动态
- 对股票财经信息做结构化入口与分层核验

## 场景标签

`科研工具` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L5:  临流观势，循源取义。观澜是面向 AI Agent 的中文互联网研究工具：会路由信源、阅读网页、观察热榜、整理证据。
> L29: 观澜不是“又一个搜索 CLI”，而是给 AI Agent 用的中文互联网研究底座：它会先判断该去哪里找，再把网页、热榜、RSS、官方源、垂类媒体和社区样本整理成可追溯的证据上下文。
> L49: 8. **可恢复研究任务**：`case` 把长研究固化为本地 Research Case，支持持久化状态、暂停、恢复、取消、过期和审计；MCP `tasks` profile 同步提供 Resources/Tasks。

## 星数曲线

```mermaid
xychart-beta
    title "shenyangs/Guanlan 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-16", "2026-12-27", "2027-01-01"]
    y-axis "stars" 52 --> 58
    line [57, 53, 54, 54]
```

2026-12-02 57 → 2027-01-01 54（-3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `5c6c9ac7d867` · [字段定义](../../DATASET.md)*
