# scrutifai/scrutifai

⭐ 7 · TypeScript · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/scrutifai/scrutifai) · [官网](https://scrutifai.com) · 组织维护

**给 AI agent 各配 Linux 桌面的多 agent 编排与观察平台**

在本地 Windows PC 上通过 Docker 为多个 AI agent 各启动一个带浏览器、LibreOffice、Python 等 81 个可选程序的 Linux 桌面；agent 组成团队分工协作，通过工单板推进任务，用户可实时观看各屏幕、中途插话、回放录像，并提供 REST API 与 Python/TypeScript SDK。支持 Claude Code、Codex、Gemini CLI 及任何 MCP 兼容 agent。需要 Docker Desktop 与 Node 20.3+，仅支持 Windows，自用免费，托管服务器版收费。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每个 agent 一个 Docker 内 Linux 桌面，可从 81 个程序清单定制
- 团队机制：一个 agent 分工、成员互写消息、交接文件、互相评审
- 实时观看各 agent 屏幕、发送消息干预，任务后回放录像
- 提供 REST API、Python/TypeScript SDK 与 npm CLI

## 适用场景

- 让多个 coding agent 协作处理软件 backlog 工单
- 实时监督 AI agent 在独立桌面上的操作过程
- 通过 API/SDK 将多 agent 桌面编排集成到自己的流程

## 场景标签

`多智能体` `GUI 自动化` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L13: You need a Windows PC with Docker Desktop and Node 20.3 or newer. If Docker Desktop is missing, the command offers 
> L15: **ScrutifAI is free on your own PC.** You bring your own AI agent and its account: Claude Code, Codex, Gemini CLI, 
> L21: - **A computer for each agent.** A Linux desktop in Docker, with a browser, LibreOffice, Python and the programs yo

## 星数曲线

```mermaid
xychart-beta
    title "scrutifai/scrutifai 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 6 --> 8
    line [7, 7]
```

2026-12-30 7 → 2027-01-02 7（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `e302a8b1e8bd` · [字段定义](../../DATASET.md)*
