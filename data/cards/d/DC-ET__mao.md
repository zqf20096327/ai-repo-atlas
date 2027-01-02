# DC-ET/mao

⭐ 45 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/DC-ET/mao) · [官网](https://mao.etarch.cn/welcome) · 个人维护 · 中文 README

**团队级自托管 AI Agent 平台：集中管理、多端接入、可审计**

Mao 将 Agent 作为团队基础设施：模型 API key、工具、基于角色的 Agent 在自有服务器上集中配置，成员通过浏览器、手机、终端、飞书/钉钉/微信或内嵌聊天组件直接使用，无需本地安装。核心是 Think-Act-Observe Agent 框架，支持后台子 Agent、版本化系统提示词、MCP/HTTP 工具、经验库归档、容器级隔离（Docker 运行时）、完整审计日志与多维度成本分析和预算拦截。产品 UI 目前为中文，国际化尚未落地。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一次部署，团队通过 Web/桌面/移动/CLI/飞书/钉钉/微信多端共享角色化 Agent
- 完整审计链路：会话轨迹、逐次调用 LLM 账本、多维成本分析与月度预算告警/拦截
- 可选 Docker 容器级隔离，CLOUD/LOCAL 双执行边界与危险操作审批
- Agent 经验库：排障路径与领域知识按角色归档，执行前检索

## 适用场景

- 为工程/运维/客服/数据分析团队分别搭建专属 Agent 并集中管理权限与费用
- 让成员在飞书/钉钉群聊中 @ 提及即可使用团队 Agent
- 通过 Embed SDK 把聊天组件嵌入内部系统
- 对 Agent 的每次会话、工具调用与 token 消耗做审计与成本治理

## 场景标签

`Agent 框架` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L28: **Mao treats agents as team infrastructure.** Models, tools and role-based agents are configured centrally on your 
> L36: - **Role-based agents** — build separate agents for engineering, ops, support and data analysis, each with its own 
> L38: - **Container-level isolation** — optionally enable the Docker runtime so cloud shells, file access and processes r

## 星数曲线

```mermaid
xychart-beta
    title "DC-ET/mao 星数(近 13 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-27", "2027-01-02"]
    y-axis "stars" 30 --> 46
    line [31, 32, 34, 36, 37, 39, 40, 41, 42, 43, 44, 45, 45]
```

2026-12-07 31 → 2027-01-02 45（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `02dfab3cfac6` · [字段定义](../../DATASET.md)*
