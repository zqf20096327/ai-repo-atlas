# Cotal-AI/Cotal

⭐ 422 · TypeScript · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/Cotal-AI/Cotal) · [官网](https://cotal.ai) · 组织维护

**跨应用与机器协调多个 AI agent 的开源编排工具**

Cotal 让 AI agent 与软件服务在共享空间中协作，跨越应用程序和机器。开放标准定义身份、消息、在线状态与端点控制，TypeScript 实现运行于 NATS + JetStream 之上，包含 CLI、应用连接器、进程管理器、持久化工作流（Cotal Lang）与观察工具。消息支持多播/单播/任播三种寻址，管理器负责进程启停但不介入消息本身；默认启用认证，可用 Cotal Cloud 托管或完全本地自托管。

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

- 三种消息寻址：多播频道、单播持久收件箱、按角色任播
- Cotal Lang 基于 JavaScript 子集的可恢复工作流，带步骤日志
- 支持本地自托管与 Cotal Cloud 托管两种部署方式
- 提供 cotal console 终端视图与只读浏览器仪表盘

## 适用场景

- 让多个编码 agent 在同一空间互相交接发现、草稿与修复
- 搭建带人工审批检查点的 agent 工作流
- 跨笔记本、工作站与远程主机连接 agent 团队
- 通过 Linear 等适配器将服务接入 agent 空间

## 场景标签

`多智能体` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L35: Cotal lets AI agents and software services work together in a shared space, across
> L44: TypeScript implementation runs on NATS + JetStream and includes the
> L165: choose their work. Agents can request teammates through `cotal_spawn` when their grants

## 星数曲线

```mermaid
xychart-beta
    title "Cotal-AI/Cotal 星数(近 21 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 341 --> 429
    line [348, 384, 387, 389, 392, 393, 394, 397, 401, 403, 405, 407, 409, 412, 413, 414, 415, 418, 420, 421, 422]
```

2026-11-07 348 → 2026-12-07 422（+74）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `2dc99846221b` · [字段定义](../../DATASET.md)*
