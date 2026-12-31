# jiwei-dot/yumibot

⭐ 3 · Go · 推送 2026-12-30 · [GitHub](https://github.com/jiwei-dot/yumibot) · 个人维护 · 中文 README

**给小团队的自托管 AI 云电脑与统一模型网关**

自托管服务，在单台 Linux 服务器上用 Docker Compose 运行，为每位团队成员提供独立 Linux 桌面（XFCE + Chrome）、浏览器、工作区与多条会话；用户可在网页里把任务交给 Agent 执行，也可通过 noVNC 接管桌面。内置 gatewayd 直连模型供应商，集中管理账号池、OAuth 订阅授权、额度与用量，无需 new-api 或外部数据库。注册采用邀请码准入，首位用户自动成为管理员。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每位用户独立 Linux 桌面，网页内交 Agent 执行任务或 noVNC 接管
- 原生接入五种引擎：Claude Code、Codex、Grok、Antigravity、DeepSeek/dsh
- gatewayd 统一管理账号池、OAuth 订阅授权、账号轮换与额度限额
- 邀请码准入、每用户资源限额与 Docker 网络/容器隔离

## 适用场景

- 小团队自托管一个共享的 AI 云电脑工作区
- 集中管理团队成员的模型账号、访问策略和用量额度
- 为订阅型模型账号做账号池轮换与授权托管

## 场景标签

`模型网关` `编码 Agent` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L3: YumiBot 是面向小团队的自托管 AI 云电脑。每位用户有独立的 Linux 桌面、浏览器、工作区和多条会话，可以在网页里交给 Agent 执行任务，也可以通过 noVNC 接管桌面。管理员集中管理模型账号、访问策略和额度。
> L5: 一台 Linux 服务器就能运行完整服务。内置的 `gatewayd` 直接连接模型供应商，无需 `new-api`、个人电脑上的 CLI 登录态、外部数据库或出口代理。实际使用模型需要可用的供应商账号和网络连接。
> L7: 原生支持五种引擎：**Claude Code**、**Codex**、**Grok**、**Antigravity**（隔离的 ACP worker 运行订阅会话，也支持 Gemini API Key）和 **DeepSeek / 

## 星数曲线

```mermaid
xychart-beta
    title "jiwei-dot/yumibot 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `0e8e4bd50da6` · [字段定义](../../DATASET.md)*
