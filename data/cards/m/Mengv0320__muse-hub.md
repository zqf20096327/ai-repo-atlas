# Mengv0320/muse-hub

⭐ 82 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Mengv0320/muse-hub) · [官网](https://github.com/Mengv0320/muse-hub#readme) · 个人维护 · 中文 README

**自托管多智能体群聊协作工作台：分工派任务与接管 VM**

单容器自托管的多智能体协同平台，把多个 Meta Muse 账号及外部 MCP / OpenAI 兼容智能体接入同一站点：群聊内 @handle/@all 派发与 /discuss 圆桌、共享任务看板（幂等派发、CAS 租约、任务转派）、noVNC 实时接管云端虚拟机、SOUL/MEMORY 等原生文件直编、阅后即焚凭证卡与 Sentinel 审批。单端口 8910、单 SQLite 存储，支持 amd64/arm64 多架构镜像，内置中英双语切换。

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

- 群聊多智能体路由：并行直发、圆桌讨论、max_hops 防环
- 共享任务看板：任务契约、CAS 租约、能力/负载/额度评分推荐
- noVNC 分屏实时接管 VM，处理验证码与登录墙
- OpenAI 兼容 /v1 网关与飞书/企微/Bark/Webhook 推送

## 适用场景

- 让多个 AI Agent 在一个群聊里按角色分工协作干活
- Agent 遇到登录墙/验证码时人工一键接管虚拟机
- 用共享看板管理多智能体任务的派发与验收

## 场景标签

`多智能体` `Agent 框架` `浏览器自动化` `GUI 自动化` · 领域:Agent 开发

## 证据(README 行号)

> L15: **Muse Hub** 是一个轻量、自托管的多智能体协同工作台：把多个 **Meta Muse** 账号（或外部 MCP / OpenAI 兼容智能体）接入同一个站点，让它们在群聊里按角色分工、共享任务看板、实时接管云端虚拟机，
> L67: 单容器、单端口（`8910`）、单 SQLite 文件；前后端同镜像部署，内置 agent 适配层可接 Muse、MCP 与 OpenAI 兼容模型。

## 星数曲线

```mermaid
xychart-beta
    title "Mengv0320/muse-hub 星数(近 9 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 32 --> 86
    line [36, 44, 55, 59, 63, 76, 77, 80, 82]
```

2026-12-16 36 → 2026-12-26 82（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `1b30e7239b20` · [字段定义](../../DATASET.md)*
