# alibaba/cc-stand

⭐ 46 · Go · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/alibaba/cc-stand) · [官网](https://alibaba.github.io/cc-stand/) · 组织维护 · 中文 README

**钉钉个人数字替身：本机 AI Agent 代起草回复，人工审批后发送**

以 Go 实现的钉钉个人工作台：通过官方 DWS CLI 以个人身份读取单聊和 @ 消息（无需加群机器人），调用本机已登录的 AI Agent CLI（内置 15 个，优先走 ACP 协议）按订阅规则起草回复草稿，由 Proxy Agent 决定忽略/回复/执行任务，外发经 send_policy（approval/auto/always）门禁，默认逐条人工审批。支持 npm、npx、预编译程序与 Go 源码构建四种安装方式；其他消息平台需自行实现 platform 接口。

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

- 内置 15 个本机 AI Agent 接入（Claude Code、Codex、Qoder、Cursor、Kimi 等，优先 ACP 协议）
- 通过官方 DWS CLI 以个人身份跟进钉钉单聊与群 @ 消息，无需添加群机器人
- send_policy 三档外发门禁，默认逐条审批，可随时接管
- Proxy/Execution 分离架构：回复起草与长程任务执行按独立 Session 派发

## 适用场景

- 让本机 AI Agent 按我的口吻代拟钉钉私聊与群 @ 回复
- 非技术岗位（HR/运营）根据自有指南生成回复草稿再人工审批
- 在网页控制台观测、插话、编辑或批准 Agent 起草的草稿

## 场景标签

`AI 助手` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L16: cc-stand 是一款开源的钉钉（DingTalk）个人 AI 助手。它通过官方 DWS CLI 接入你的账号，让本机的 Claude Code、Codex、Qoder 等 Agent 跟进单聊和群聊，用你的口吻起草回复。**默
> L136: cc-stand 用 Go（Golang）实现多 Agent 协作。Proxy 负责理解消息和起草回复，Execution 在独立会话中执行任务，工作台让你随时查看进度、补充信息或接手。
> L141: - **Session 隔离的 ACP-First Execution**：长程工程任务按独立 **Session 与 Workspace** 派发给 15 类内置 Agent Runtime（优先走 **ACP 协议**，Pr

## 星数曲线

```mermaid
xychart-beta
    title "alibaba/cc-stand 星数(近 12 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 16 --> 48
    line [18, 19, 24, 27, 29, 32, 35, 37, 38, 45, 46, 46]
```

2026-12-16 18 → 2027-01-02 46（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `a3d34c731144` · [字段定义](../../DATASET.md)*
