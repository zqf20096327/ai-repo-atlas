# BrokkAi/mjolnir

⭐ 143 · Go · GPL-3.0 · 推送 2026-12-16 · [GitHub](https://github.com/BrokkAi/mjolnir) · [官网](https://mjolnir.slopcop.com/) · 组织维护

**多编码 Agent 的终端/Web 控制平面：持久会话与配额管理**

Rust 编写的终端仪表盘与后台服务，基于 Agent Client Protocol 管理多个编码 Agent（Claude Code、Codex、Kimi Code、Grok Build、Muse Code、OpenCode、DSH、Antigravity）。会话可在本地、容器、SSH 主机或 EC2 运行，关闭终端后继续工作；支持会话跨账户/跨 Agent/跨机器迁移、多账户配额监控、子 Agent 委派、独立工作区隔离与推送前代码审查。默认通过托管分类器 Jev 判断 Agent 状态，可在设置中关闭。提供终端、桌面与 Web 三种界面，GPL-3.0-only 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 会话脱离终端持续运行，支持 detach/reattach 与检查点恢复
- 每个会话可独立工作区隔离，避免相互干扰
- 多账户配额视图，限额会话可在重置后自动恢复
- 支持跨账户、跨 Agent、跨机器迁移会话

## 适用场景

- 同时管理多个仓库的多个编码 Agent 会话
- 离开电脑后让编码任务继续运行
- 用不同订阅账户监控各 Agent 的配额使用

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: Mjolnir (`mj`) is a terminal dashboard and background service for Claude Code,
> L30: Running one agent in one terminal needs no help. Mjolnir is for when you have

## 星数曲线

```mermaid
xychart-beta
    title "BrokkAi/mjolnir 星数(近 17 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17"]
    y-axis "stars" 115 --> 145
    line [117, 120, 121, 119, 120, 121, 122, 123, 124, 125, 132, 133, 135, 137, 141, 143, 143]
```

2026-11-18 117 → 2026-12-17 143（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `c1daa35d3067` · [字段定义](../../DATASET.md)*
