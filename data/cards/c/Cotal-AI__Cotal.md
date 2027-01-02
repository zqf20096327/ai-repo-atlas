# Cotal-AI/Cotal

⭐ 439 · TypeScript · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/Cotal-AI/Cotal) · [官网](https://cotal.ai) · 组织维护

**跨应用与机器协调多个 AI agent 的消息与编排工具**

Cotal 提供 agent 与服务在共享空间中的协调：定义身份、消息、在场与端点控制，TypeScript 实现运行在 NATS + JetStream 上，包含 CLI、应用连接器、进程管理器、持久化工作流（Cotal Lang）与观察工具。消息支持多播、单播与任意播三种投递方式，管理器负责启停进程但不介入 agent 间消息。可通过托管云或本地自建方式运行，支持 Claude Code、OpenCode、Codex 等多个编码 agent 的连接器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨应用与机器连接 agent，支持多播/单播/anycast 三种消息投递
- NATS + JetStream 上的 TypeScript 实现，含 CLI、进程管理器与持久化工作流
- 提供 Claude Code、OpenCode、Codex 等应用连接器
- 浏览器演示页无需安装即可查看脚本化场景

## 适用场景

- 让多个编码 agent 在同一空间交接发现、草稿与修复结果
- 搭建带人工审批检查点的 agent 工作流
- 在终端 console 中查看 agent 团队与消息流

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L35: Cotal lets AI agents and software services work together in a shared space, across
> L43: The open standard defines identity, messaging, presence and endpoint control. The
> L165: choose their work. Agents can request teammates through `cotal_spawn` when their grants

## 星数曲线

```mermaid
xychart-beta
    title "Cotal-AI/Cotal 星数(近 17 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-21", "2026-12-24", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 416 --> 441
    line [418, 420, 421, 422, 421, 423, 424, 426, 428, 430, 433, 434, 436, 437, 438, 439, 439]
```

2026-12-04 418 → 2027-01-02 439（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `e2d5fa21049d` · [字段定义](../../DATASET.md)*
