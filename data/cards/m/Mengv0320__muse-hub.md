# Mengv0320/muse-hub

⭐ 59 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/Mengv0320/muse-hub) · [官网](https://github.com/Mengv0320/muse-hub#readme) · 个人维护 · 中文 README

**自托管多智能体工作台：群聊协作、任务看板与 VM 接管**

将多个 Meta Muse 账号或外部 MCP / OpenAI 兼容智能体接入同一站点的自托管协同工作台，提供 @handle/@all 并行直发的群聊、带任务契约与 CAS 租约的共享看板、noVNC 虚拟机实时接管与分屏指挥、SOUL.md/MEMORY.md 等原生文件的网页编辑与三层记忆机制，以及阅后即焚密文卡片与 Sentinel 审批策略。单容器、单端口 8910 部署，内置中英双语切换，MIT 协议开源。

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

- 群聊协作：@handle/@all 直发、/discuss 圆桌讨论、max_hops 防环
- 共享任务看板：任务契约、幂等派发、CAS 租约与安全转派
- noVNC 虚拟机实时接管、分屏对话与远程剪贴板同步
- SOUL/MEMORY 网页直编与三层记忆（钉选/摘要/滑窗）

## 适用场景

- 让多个 AI 智能体在群聊中按角色分工协作
- 通过共享看板派发与转派智能体任务
- 远程接管云端虚拟机处理验证码与登录墙
- 统一管理智能体的身份与记忆文件

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L15: **Muse Hub** 是一个轻量、自托管的多智能体协同工作台：把多个 **Meta Muse** 账号（或外部 MCP / OpenAI 兼容智能体）接入同一个站点，让它们在群聊里按角色分工、共享任务看板、实时接管云端虚拟机，
> L42: - **群聊协作与极致省 Token**：`@handle` / `@all` 并行直发、`/discuss` 顺序圆桌讨论与结论沉淀、总管优先智能路由、`max_hops` 防环；零上下文直发架构，历史消息由智能体按需通过本地 

## 星数曲线

```mermaid
xychart-beta
    title "Mengv0320/muse-hub 星数(近 4 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 34 --> 61
    line [36, 44, 55, 59]
```

2026-12-16 36 → 2026-12-19 59（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `8f654d4fa14e` · [字段定义](../../DATASET.md)*
