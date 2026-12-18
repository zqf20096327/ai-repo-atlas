# Mengv0320/muse-hub

⭐ 55 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/Mengv0320/muse-hub) · [官网](https://linux.do/) · 个人维护 · 中文 README

**自托管多智能体工作台：群聊协作、任务看板与 VM 接管**

将多个 Meta Muse 账号接入同一自托管站点，提供多智能体协作环境：群聊按 @handle 路由并支持 max_hops 防环与频道级会话隔离，任务看板含任务契约、幂等派发与 CAS 租约，noVNC 实时接管云端虚拟机，并可读写原生的 SOUL.md/MEMORY.md 等角色文件。单容器部署、单端口 8910，内置云端浏览器登录 Meta 账号，采用 MIT 许可。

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

- 群聊协作：@handle/@all//discuss 路由、max_hops 防环、频道级会话隔离
- 任务看板：任务契约/验收标准、幂等派发、CAS 租约
- VM 实时接管：noVNC 画面、分屏指挥、一键接管/交还
- 原生 SOUL.md/IDENTITY.md/AGENTS.md/USER.md/MEMORY.md 读写

## 适用场景

- 让多个 AI 账号在群聊中按角色分工协作
- 通过任务看板派发与验收 agent 任务
- 实时指挥并接管 agent 操作的云端虚拟机

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L13: **Muse Hub** 是一个自托管的多智能体工作台：把多个 Meta Muse 账号接入同一个站点，让它们在群聊里按角色分工、共享任务看板、实时接管云端虚拟机，并直接读写原生的 `SOUL.md` / `MEMORY.md`。
> L35: - **群聊协作**：`@handle` / `@all` / `/discuss` 路由、`max_hops` 防环、频道级会话隔离。

## 星数曲线

```mermaid
xychart-beta
    title "Mengv0320/muse-hub 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 35 --> 56
    line [36, 44, 55]
```

2026-12-16 36 → 2026-12-18 55（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `8d8c950b78c0` · [字段定义](../../DATASET.md)*
