# anywhere-labs/Agents-Anywhere

⭐ 4,034 · TypeScript · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/anywhere-labs/Agents-Anywhere) · [官网](https://agents-anywhere.com) · 组织维护 · 中文 README

**跨设备管理 AI Agent 会话与任务的开源工作台**

工作台产品：在工作设备上通过 Connector 与 Runtime（Codex、Claude Code、DeepSeek Harness/DSH）连接 Agent，用户从桌面、手机、平板或 Web 客户端查看会话、审批工具调用、回复输入请求、管理文件与远程终端。Agent 在工作设备本地执行，客户端仅做控制；服务端可使用 Cloud 或以 Docker Compose 自托管（含 PostgreSQL、Redis）。提供 macOS/Windows/Linux 安装包及 iOS/Android 客户端。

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

- 通过 Connector RPC 在手机/Web 远程控制工作设备上的 Agent
- 支持 Codex、Claude Code、DSH 三种 Runtime，可配置模型、权限与操作
- Docker Compose 自托管服务端（PostgreSQL、Redis、迁移任务、Web）
- 多端客户端：桌面安装包、iOS/Android、Web，可接 Cloud 或自托管

## 适用场景

- 离开电脑后在手机上查看和推进 Agent 任务
- 自托管服务端管理个人 Agent 会话与工作区
- 在无图形界面的服务器上用 Connector CLI 接入 Agent

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L1: Agents Anywhere：跨设备的开源 Agent 工作台。支持 Codex、Claude Code 和 DeepSeek Harness，更多 Agent 即将支持。
> L16: **Agents Anywhere** 是跨设备的开源 Agent 工作台。连接运行 **Codex、Claude Code 或 DeepSeek Harness** 的工作设备，在桌面、手机和 Web 查看会话、回复请求、管理文
> L68: Runtime 是工作设备上运行和连接 Agent 的组件。模型账号和调用费用遵循所使用 Agent 的规则。各 Runtime 的能力存在差异，具体操作以客户端显示为准。DSH 接入说明 →

## 星数曲线

```mermaid
xychart-beta
    title "anywhere-labs/Agents-Anywhere 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 3272 --> 4103
    line [3341, 3380, 3404, 3438, 3477, 3524, 3553, 3585, 3618, 3645, 3681, 3712, 3770, 3794, 3823, 3841, 3853, 3882, 3916, 3939, 3952, 3961, 3973, 3995, 4034, 4034]
```

2026-11-12 3,341 → 2026-12-11 4,034（+693）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `849b13bc7469` · [字段定义](../../DATASET.md)*
