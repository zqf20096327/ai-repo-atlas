# alibaba/cc-stand

⭐ 27 · Go · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/alibaba/cc-stand) · [官网](https://alibaba.github.io/cc-stand/) · 组织维护 · 中文 README

**钉钉个人数字替身工作台：本机 AI Agent 代拟回复待你审批**

以 Go 实现的工作台，通过钉钉官方 DWS CLI 接入个人账号，让本机已登录的 AI Agent（内置 15 个适配，经 ACP 协议派发）跟进单聊和群里 @ 你的消息，按你的口吻起草回复。默认 approval 策略逐条审批后才以本人身份发送，也可改为 auto/always；Proxy Agent 负责理解与分流，Execution 在隔离 Session 执行任务且不能直接发消息。无需添加群机器人；目前仅支持钉钉平台。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 15 个本机 AI Agent 适配（Claude Code、Codex、Qoder、Kimi CLI 等，优先走 ACP 协议）
- 经官方 DWS CLI 以个人身份接入钉钉单聊/群聊，无需加群机器人
- send_policy 三档外发门禁（approval/auto/always），默认逐条审批
- Proxy/Execution 分层：Session 隔离执行任务，禁止直接外发 IM 消息

## 适用场景

- 让 AI 代拟钉钉回复，我逐条审批后再发送
- 下班或开会期间后台托管日常消息，随时接管
- 工程师场景：让 Agent 先查看代码改动并起草说明回复

## 场景标签

`多智能体` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L11: cc-stand 通过钉钉（DingTalk）官方 DWS CLI 接入你的个人账号，让本机的 Claude Code、Codex、Qoder 等 AI Agent 跟进单聊和群聊，用你的口吻拟好回复。**默认等你确认后，才会以你
> L119: cc-stand 用 Go（Golang）实现多 Agent 协作。Proxy 负责理解消息和起草回复，Execution 在独立会话中执行任务，工作台让你随时查看进度、补充信息或接手。
> L124: - **Session 隔离的 ACP-First Execution**：长程工程任务按独立 **Session 与 Workspace** 派发给 15 类内置 Agent Runtime（优先走 **ACP 协议**，Pr

## 星数曲线

```mermaid
xychart-beta
    title "alibaba/cc-stand 星数(近 4 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 17 --> 28
    line [18, 19, 24, 27]
```

2026-12-16 18 → 2026-12-19 27（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `f81099988604` · [字段定义](../../DATASET.md)*
