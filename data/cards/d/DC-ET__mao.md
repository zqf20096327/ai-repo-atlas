# DC-ET/mao

⭐ 45 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/DC-ET/mao) · [官网](https://mao.etarch.cn/welcome) · 个人维护 · 中文 README

**团队自托管 AI Agent 平台：集中管理角色型 Agent 与审计成本**

自托管的团队级 Agent 平台：模型密钥、工具、RBAC 权限在自有服务器集中配置，成员通过 Web、桌面（Electron）、Android、CLI、飞书/钉钉/微信及可嵌入 chat widget 使用同一批角色 Agent。核心为 Think-Act-Observe 执行框架，含后台子 Agent、经验库归档、会话与逐调用 LLM 账单审计、按全局/用户/Agent 的月度预算告警与拦截，可选 Docker 每用户容器隔离及 CLOUD/LOCAL 双执行边界。部署依赖 MySQL 8 与 Node.js 22+，产品 UI 当前仅中文。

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

- 多客户端共用：Web/桌面/Android/CLI/飞书/钉钉/微信/Embed SDK
- 完整审计链路：会话轨迹、逐调用 LLM 账单、多维成本分析与预算拦截
- 可选 Docker 容器隔离与 CLOUD/LOCAL 双执行边界
- 后台子 Agent 与按 Agent 归档的经验库

## 适用场景

- 团队集中管理模型 API key 与 Agent 权限，成员零安装使用
- 在 IM 群聊中 @ Agent 处理任务并查看进度
- 对 Agent 会话与成本做审计与月度预算管控
- 将 Agent 以 chat widget 嵌入内部系统

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5:  Self-hosted AI agent platform for teams
> L28: **Mao treats agents as team infrastructure.** Models, tools and role-based agents are configured centrally on your 
> L36: - **Role-based agents** — build separate agents for engineering, ops, support and data analysis, each with its own 

## 星数曲线

```mermaid
xychart-beta
    title "DC-ET/mao 星数(近 13 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-27", "2027-01-01"]
    y-axis "stars" 30 --> 46
    line [31, 32, 34, 36, 37, 39, 40, 41, 42, 43, 44, 45, 45]
```

2026-12-07 31 → 2027-01-01 45（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `768918761f71` · [字段定义](../../DATASET.md)*
