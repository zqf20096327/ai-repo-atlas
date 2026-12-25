# DC-ET/mao

⭐ 44 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/DC-ET/mao) · [官网](https://mao.etarch.cn/welcome) · 个人维护 · 中文 README

**团队自托管 AI Agent 平台，统一管理角色化智能体**

面向团队的自托管 AI Agent 基础设施：在自有服务器上集中配置模型 API key、工具与角色化 Agent，成员通过浏览器、手机、终端、飞书/钉钉/微信或嵌入 SDK 使用，无需本地安装。关键机制包括后台子 Agent 委派、版本化系统提示词、按用户容器隔离、会话与成本审计日志、月度预算告警与拦截，以及按 Agent 归档的经验库。README 注明产品界面当前仅中文，国际化尚未落地。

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

- 一套部署服务 Web、桌面、移动、CLI、飞书/钉钉/微信多端
- 容器级隔离（Docker runtime）与分级权限、危险操作审批
- 完整审计链路：会话轨迹、LLM 调用账本、多维成本分析与预算拦截
- CLOUD/LOCAL 双执行边界与后台子 Agent 并发执行

## 适用场景

- 团队集中管理模型 API key 与 RBAC 权限
- 在飞书/钉钉群聊中 @ Agent 分派任务
- 为工程、运维、客服等角色分别搭建专属 Agent
- 对 Agent 用量与成本做预算管控和审计

## 场景标签

`Agent 框架` `多智能体` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Self-hosted AI agent platform for teams
> L36: - **Role-based agents** — build separate agents for engineering, ops, support and data analysis, each with its own 

## 星数曲线

```mermaid
xychart-beta
    title "DC-ET/mao 星数(近 12 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 30 --> 45
    line [31, 32, 34, 36, 37, 39, 40, 41, 42, 43, 44, 44]
```

2026-12-07 31 → 2026-12-25 44（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `4d5b3aef2b19` · [字段定义](../../DATASET.md)*
