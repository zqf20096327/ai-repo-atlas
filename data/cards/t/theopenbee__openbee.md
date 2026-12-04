# theopenbee/openbee

⭐ 56 · Go · AGPL-3.0 · 推送 2026-12-01 · [GitHub](https://github.com/theopenbee/openbee) · [官网](https://www.theopenbee.com/) · 个人维护 · 中文 README

**把 agent CLI 编排为常驻多智能体团队的自托管协调器**

OpenBee 将已安装的 agent CLI（Claude Code、Codex、pi、OpenCode）编排为一组常驻 worker，由协调者 Bee 分发任务；支持桌面应用、浏览器与聊天渠道（Lark、钉钉、企微、微信、Telegram、Discord、Linear）访问，任务可即时、延时或按 cron 调度执行，每个 worker 拥有独立引擎、工作目录与规则。自身不带模型，需预装并登录至少一个 agent CLI。提供桌面安装包与 npm 全局安装的服务器/CLI 两种形态，数据存于 ~/.openbee。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将 Claude Code、Codex、pi、OpenCode 编排为多 worker 常驻团队
- 桌面/浏览器/多聊天渠道入口，任务可在同一聊天中返回结果
- 支持即时、延时与 cron 定时任务调度
- 插件市场安装引擎与聊天通道，可自托管

## 适用场景

- 通过聊天把编码任务分派给多个并行 agent worker
- 在 Lark、钉钉或 Telegram 里远程向机器上的 agent 派活
- 用 cron 定时让 agent 在服务器上执行例行工作

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: OpenBee turns the agent CLIs you already use — **Claude Code**, **Codex**, **pi** or **OpenCode** — into a team of a
> L28: **You need** one agent CLI — Claude Code, Codex, pi or OpenCode — installed and signed in. OpenBee drives it and sh

## 星数曲线

```mermaid
xychart-beta
    title "theopenbee/openbee 星数(近 11 点)"
    x-axis ["2026-11-01", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-18", "2026-11-19", "2026-11-22", "2026-11-26", "2026-11-30", "2026-12-03", "2026-12-04"]
    y-axis "stars" 31 --> 59
    line [34, 33, 42, 48, 49, 53, 54, 56, 57, 56, 56]
```

2026-11-01 34 → 2026-12-04 56（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `7a926487b950` · [字段定义](../../DATASET.md)*
