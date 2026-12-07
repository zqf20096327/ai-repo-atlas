# BrokkAi/mjolnir

⭐ 133 · Rust · GPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/BrokkAi/mjolnir) · [官网](https://mjolnir.slopcop.com/) · 组织维护

**给多编码 Agent 用户统一管理会话、环境与配额的控制台**

Mjolnir 是一个 Rust 编写的终端仪表盘与后台服务，同时提供 Web UI，用于管理 Claude Code、Codex、Kimi Code 等多种遵循 Agent Client Protocol 的编码 Agent。支持持久会话（关闭终端后继续运行）、会话在账户/Agent/机器间迁移、Docker/Podman/SSH/EC2 等隔离运行环境、订阅配额监控、跨 Agent 任务委派、独立代码评审、HTTP API 与 `mj acp` 脚本化控制。默认会话状态通过托管分类器 Jev 识别，可在设置中关闭。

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

- 会话脱离终端继续运行，可在账户、Agent、机器间迁移并带检查点验证
- 每个会话可在本地、Docker/Podman 容器、SSH 主机或 EC2 上隔离运行
- 监控多账户订阅配额与主机容量，触限会话可在重置后自动恢复
- 提供终端与 Web UI、HTTP API 及供编辑器接入的 ACP 接口

## 适用场景

- 同时管理多个仓库、多个订阅下的编码 Agent 会话
- 让长时间任务在离开电脑后继续运行并在需要时通知我
- 在不同模型或账户之间迁移进行中的会话而不丢失进度
- 提交前用独立的 reviewer Agent 检查代码

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: Mjolnir (`mj`) is a terminal dashboard and background service for Claude Code,
> L6: Codex, Kimi Code, Grok Build, Muse Code, OpenCode, DSH, and Antigravity. Each session runs
> L57:  API, or `mj acp` for editors.

## 星数曲线

```mermaid
xychart-beta
    title "BrokkAi/mjolnir 星数(近 17 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 102 --> 135
    line [104, 114, 115, 118, 117, 120, 121, 119, 120, 121, 122, 123, 124, 125, 132, 133, 133]
```

2026-11-07 104 → 2026-12-07 133（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `252574551799` · [字段定义](../../DATASET.md)*
