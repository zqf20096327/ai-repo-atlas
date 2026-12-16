# anywhere-labs/Agents-Anywhere

⭐ 4,082 · TypeScript · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/anywhere-labs/Agents-Anywhere) · [官网](https://agents-anywhere.com) · 组织维护 · 中文 README

**在手机/桌面/Web 远程管理运行于工作设备的 AI Agent**

跨设备的开源 Agent 工作台：在工作设备上通过 Connector 与 Runtime 运行 Codex、Claude Code、DeepSeek Harness 等编码 Agent，用户从桌面客户端、iOS/Android/Web 查看会话时间线、审批工具调用、回复输入请求、管理文件与远程终端。支持 Cloud 或自托管（Docker Compose 含 PostgreSQL/Redis/Server）。限制：Agent 在工作设备执行，远程使用需设备保持开机联网，各 Runtime 能力有差异。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多端客户端（macOS/Windows/iOS/Android/Web/Connector CLI）访问同一服务与账号
- 会话时间线、工具审批、远程 shell 与交互式终端管理
- 支持 Cloud 与 Docker 自托管部署，Server 架构含 PostgreSQL 与 Redis
- Agent 在工作设备本地执行，手机只做控制端

## 适用场景

- 在手机上查看并回复工作电脑上编码 Agent 的审批请求
- 团队自托管服务统一管理多台设备的 Agent 会话
- 在无图形界面的服务器上通过 Connector CLI 接入 Agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L16: **Agents Anywhere** 是跨设备的开源 Agent 工作台。连接运行 **Codex、Claude Code 或 DeepSeek Harness** 的工作设备，在桌面、手机和 Web 查看会话、回复请求、管理文
> L68: Runtime 是工作设备上运行和连接 Agent 的组件。模型账号和调用费用遵循所使用 Agent 的规则。各 Runtime 的能力存在差异，具体操作以客户端显示为准。DSH 接入说明 →
> L89: Agent 使用 Connector 所在机器的工作区与权限。可以连接 Cloud，也可以在自己的服务器上部署 Agents Anywhere 服务。

## 星数曲线

```mermaid
xychart-beta
    title "anywhere-labs/Agents-Anywhere 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 3416 --> 4153
    line [3477, 3524, 3553, 3585, 3618, 3645, 3681, 3712, 3770, 3794, 3823, 3841, 3853, 3882, 3916, 3939, 3952, 3961, 3973, 3995, 4034, 4050, 4068, 4081, 4092, 4082]
```

2026-11-17 3,477 → 2026-12-16 4,082（+605）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `11ddaad1a52a` · [字段定义](../../DATASET.md)*
