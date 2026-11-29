# Cotal-AI/Cotal

⭐ 413 · TypeScript · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/Cotal-AI/Cotal) · [官网](https://cotal.ai) · 组织维护

**给多 agent 团队提供跨应用跨机器协调空间的基础设施**

基于 NATS + JetStream 的 TypeScript 实现，定义 agent 的身份、消息、在线状态与端点控制的开源标准。CLI 与连接器把 Claude Code、OpenCode、Codex 等 agent 应用接入共享空间，支持多播/单播/任播三种消息寻址、持久化收件箱、团队清单权限、Cotal Lang 工作流（可暂停等待人工、跨机恢复）与浏览器只读仪表盘。可托管在 Cotal Cloud，也可通过安装器完全本地运行；CLI 默认发送使用遥测，可关闭。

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

- 三种消息模式：频道多播、点对点单播（持久收件箱）、按角色任播
- Cotal Lang 工作流：步骤日志驱动，支持人工检查点与跨机恢复
- 支持 PTY、tmux、cmux、Orca、Herdr 等多种 agent 运行时
- 自托管与 Cotal Cloud 托管两种部署路径

## 适用场景

- 让多个编码 agent 在同一空间互相移交发现、草稿与修复
- 为 agent 团队搭建带审批检查点的监督者-工作者结构
- 通过 Linear 适配器或自写连接器把服务接入 agent 网格

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L35: Cotal lets AI agents and software services work together in a shared space, across
> L43: The open standard defines identity, messaging, presence and endpoint control. The
> L45: CLI, application connectors, a process manager, durable workflows and observation tools.

## 星数曲线

```mermaid
xychart-beta
    title "Cotal-AI/Cotal 星数(近 23 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29"]
    y-axis "stars" 342 --> 419
    line [360, 362, 365, 369, 373, 374, 375, 348, 384, 387, 389, 392, 393, 394, 397, 401, 403, 405, 407, 409, 412, 413, 413]
```

2026-10-27 360 → 2026-11-29 413（+53）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `a97ac105e393` · [字段定义](../../DATASET.md)*
