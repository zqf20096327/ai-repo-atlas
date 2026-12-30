# TraX22/HydraOps

⭐ 13 · TypeScript · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/TraX22/HydraOps) · [官网](https://hydraops.org) · 个人维护

**自托管多智能体桌面/服务器应用：个人用多个 AI 代理并行干活**

开源自托管应用，多个各自带人格、模型、工具与记忆的代理在同一聊天中并行执行研究、编码、图像、视频与 3D 任务。以 Windows 桌面安装包或 Linux 无头服务器运行，支持 API 模型与经 OpenAI 兼容接口接入的本地模型。关键机制包括代理人格以 Markdown 文件编辑、Git worktree 隔离的代码项目、逐条命令审批、凭证防火墙与工具过滤、Telegram 远程交互与定时任务。当前尚无容器镜像，源码运行需 Node 22、pnpm 9 与 nats-server。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 代理人格由六个 Markdown 文件构成，可在界面内编辑
- 永久记忆与全文检索基于文件与 SQLite，无向量数据库
- 凭证防火墙与工具过滤：密钥加密存于项目外，危险操作逐条审批
- 支持 Agent Skills 格式技能与 MCP 服务器连接目录

## 适用场景

- 让多个代理并行做研究、写代码、生成图像视频
- 代理在独立分支改代码，我审 diff 后合并
- 通过 Telegram 手机端指挥代理并远程审批操作

## 场景标签

`多智能体` `AI 助手` `编码 Agent` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L15: HydraOps is an open-source app where several AI agents work for you in one chat. Each
> L22: Kimi, GLM, MiniMax, OpenRouter, Perplexity, Leonardo) and with local models through any

## 星数曲线

```mermaid
xychart-beta
    title "TraX22/HydraOps 星数(近 4 点)"
    x-axis ["2026-12-19", "2026-12-23", "2026-12-24", "2026-12-30"]
    y-axis "stars" 9 --> 14
    line [10, 11, 13, 13]
```

2026-12-19 10 → 2026-12-30 13（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `cede96730a2e` · [字段定义](../../DATASET.md)*
