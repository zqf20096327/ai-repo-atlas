# cookie-zl/colony-agents

⭐ 8 · JavaScript · Apache-2.0 · 推送 2026-11-25 · [GitHub](https://github.com/cookie-zl/colony-agents) · 个人维护 · 中文 README

**团队共享的多租户 Agent 云端部署平台**

将 DeepSeek Harness（dsh）部署到云端的多租户 Agent 基础设施：一个团队一个实例，提供账号准入、审计、卷/子域/数据隔离与闲置休眠唤醒；技能与 MCP 以带版本的市场包分发，支持公共/团队私有/点对点分享；会话经钉钉 Stream 或飞书回调进入群聊，可按岗位配置多个数字员工。通过 Docker Compose 或 Helm 部署，单实例有状态，README 声明尚未到 1.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 一团队一实例的多租户隔离（进程/卷/子域/数据库行）
- 技能与 MCP 带版本市场，安装台账与升级回滚
- 钉钉/飞书群 @ 数字员工，群间会话隔离与 msgId 幂等去重
- 会话存算分离：容器可丢，会话与产物入对象层

## 适用场景

- 给团队部署共用且租户隔离的 Agent 实例
- 在钉钉/飞书群里接入数字员工回答业务问题
- 统一管理团队技能与 MCP 连接器的版本分发
- 为 Agent 平台补充账号、审计与密钥管理

## 场景标签

`AI 助手` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L20: 一句话：**把 DeepSeek Harness（下称 dsh）部署到云上，做成一套多租户的 Agent 基础设施——团队共用、能力可装、群里可用。**
> L35: 它不重写 Agent，也不做新的聊天前端。它是 Agent 的**物业**——门禁、水电、保洁、消防。

## 星数曲线

```mermaid
xychart-beta
    title "cookie-zl/colony-agents 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-04", "2026-12-08"]
    y-axis "stars" 6 --> 9
    line [7, 8, 8]
```

2026-11-26 7 → 2026-12-08 8（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-26 · 置信度 high · 依据 README sha `41d7039a4988` · [字段定义](../../DATASET.md)*
