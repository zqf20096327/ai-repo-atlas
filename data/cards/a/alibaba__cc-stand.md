# alibaba/cc-stand

⭐ 46 · Go · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/alibaba/cc-stand) · [官网](https://alibaba.github.io/cc-stand/) · 组织维护 · 中文 README

**让本机 AI Agent 以你的口吻起草钉钉回复并待审批**

以 Go 编写并通过 npm 分发的钉钉个人数字替身工作台：通过官方 DWS CLI 以个人账号身份读取单聊和群内 @ 消息，调用本机已登录的 AI Agent（内置 15 类，如 Claude Code、Codex、Qoder）起草回复。架构上分常驻 Proxy Agent（理解上下文、决定忽略/回复/执行）与 Session 隔离的 Execution Agent（ACP 协议派发长程任务）；所有外发经 send_policy 门禁，默认 approval 逐条审批，也可设为 auto 或 always。提供 Web 控制台与 TUI 观测、插话。源码构建需 Go 1.25+ 与 Node.js 24。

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

- 内置 15 类本机 AI Agent（Claude Code/Codex/Qoder/Qwen 等），优先走 ACP 协议
- 经官方 DWS CLI 以个人身份跟进消息，无需添加群机器人
- 默认审批后发送，支持 approval/auto/always 三档 send_policy 与出站重复闸门
- Proxy 与 Execution 双 Agent 架构，长程任务按独立 Session 隔离派发

## 适用场景

- 让 AI 代为起草日常钉钉私聊与群 @ 回复，本人审批后发送
- 工程师让 Agent 检查他人发来的代码改动并回复复核意见
- HR/运营根据自有资料整理回复清单，待确认事项留给自己

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L17: cc-stand 是一款开源的钉钉（DingTalk）个人 AI 助手。它通过官方 DWS CLI 接入你的账号，让本机的 Claude Code、Codex、Qoder 等 Agent 跟进单聊和群聊，用你的口吻起草回复。**默
> L137: cc-stand 用 Go（Golang）实现多 Agent 协作。Proxy 负责理解消息和起草回复，Execution 在独立会话中执行任务，工作台让你随时查看进度、补充信息或接手。
> L142: - **Session 隔离的 ACP-First Execution**：长程工程任务按独立 **Session 与 Workspace** 派发给 15 类内置 Agent Runtime（优先走 **ACP 协议**，Pr

## 星数曲线

```mermaid
xychart-beta
    title "alibaba/cc-stand 星数(近 11 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 16 --> 48
    line [18, 19, 24, 27, 29, 32, 35, 37, 38, 45, 46]
```

2026-12-16 18 → 2027-01-01 46（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `4d1a04c2eada` · [字段定义](../../DATASET.md)*
