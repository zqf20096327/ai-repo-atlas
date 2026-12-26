# StaysUp/agentbus-cockpit

⭐ 39 · TypeScript · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/StaysUp/agentbus-cockpit) · [官网](https://agentbus.art) · 组织维护

**AgentBus 的自托管浏览器驾驶舱：查看会话、轮次、模型调用与成本**

为 AgentBus 提供的浏览器界面，展示 agent 会话、每个轮次、每次模型调用及其成本；仅使用公开的 AgentBus API。cockpit 随 AgentBus 发布（agentbus up 直接提供），本仓库面向开发 cockpit 本身：需 Node.js 20.19+/22.12+ 与同版本运行中的 AgentBus，npm ci 启动 Vite dev server，通过复制 token 文件连接。支持 recorded 示例模式、runner 机器审批、订阅与 OpenRouter key 集中配置。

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

- 展示每个轮次的模型调用、成本、prompt、事件与工具
- 仅基于公开 AgentBus API，程序可读取同样数据
- 支持多 harness（Claude Code、Codex、Antigravity）与订阅/OpenRouter 两种接入方式
- Runner 机器管理与集中式 Settings（权限/隔离/限制）

## 适用场景

- 查看 agent 会话中每次模型调用的明细与成本
- 在一条对话中让不同 agent 接续处理轮次
- 管理多台 runner 机器与各机器的执行策略

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L13: It shows your agents' sessions, every turn, every model call and its cost. It uses only the public
> L21: This repository is for working on the cockpit itself, with its dev server.

## 星数曲线

```mermaid
xychart-beta
    title "StaysUp/agentbus-cockpit 星数(近 14 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 17 --> 41
    line [19, 20, 21, 22, 25, 26, 27, 28, 29, 30, 33, 38, 39, 39]
```

2026-11-27 19 → 2026-12-26 39（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `dee72c70e16b` · [字段定义](../../DATASET.md)*
