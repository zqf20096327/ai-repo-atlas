# StaysUp/agentbus-cockpit

⭐ 33 · TypeScript · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/StaysUp/agentbus-cockpit) · [官网](https://agentbus.art) · 组织维护

**AgentBus 的自托管浏览器驾驶舱：查看会话、模型调用与成本**

面向 AgentBus 的参考驾驶舱，以 Web 界面展示 agent 会话、每轮对话、每次模型调用及其成本；仅通过公共 AgentBus API 读取数据。核心机制：保存的 agent（harness+模型接入方式+模型名）、会话在沙箱副本上运行并在 turn 应用后才改动原文件夹、Runner 机器审批与多机部署、Settings 集中管理权限/配置/隔离/限制与订阅令牌。该仓库用于开发驾驶舱本身；普通使用由 `agentbus up` 内置提供，无需本仓库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 展示每个 turn 的结果、prompt、事件、模型调用及成本
- agent 抽象为 harness+接入方式+模型的保存配置，支持订阅或 OpenRouter key
- 会话在文件夹沙箱副本上运行，turn 应用后才改原文件夹
- Runner 页面管理与审批多台机器，Settings 支持 JSON 策略

## 适用场景

- 查看多个 agent 会话中每次模型调用的成本明细
- 在对话中让其他 agent 参与同一会话协作
- 统一管理多台机器上的 agent 运行与权限配置

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L13: It shows your agents' sessions, every turn, every model call and its cost. It uses only the public
> L21: This repository is for working on the cockpit itself, with its dev server.
> L67: - **An agent is a saved setup**: a harness (Claude Code, Codex or Antigravity), how it reaches a

## 星数曲线

```mermaid
xychart-beta
    title "StaysUp/agentbus-cockpit 星数(近 12 点)"
    x-axis ["2026-11-24", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 18 --> 34
    line [19, 20, 21, 22, 25, 26, 27, 28, 29, 30, 33, 33]
```

2026-11-24 19 → 2026-12-23 33（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `cc0f90ed6665` · [字段定义](../../DATASET.md)*
