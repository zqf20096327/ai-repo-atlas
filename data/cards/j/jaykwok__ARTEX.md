# jaykwok/ARTEX

⭐ 226 · Go · AGPL-3.0 · 推送 2026-12-14 · [GitHub](https://github.com/jaykwok/ARTEX) · 个人维护 · 中文 README

**安全研究者用的 AI 自主渗透测试平台（本地单二进制）**

ARTEX 是一个 AI 自主渗透测试系统，采用 Go 单体后端（CloudWeGo Eino ADK 多 Agent 协同）+ React 19/Vite 前端内嵌单二进制 + 纯 Go SQLite 存储。系统用资产图与探索图双图结构记录目标资产与任务推进，planner/worker 事件驱动闭环执行探测，支持 StealthCDP 浏览器工具、MCP 接入、工具审批门、SSE 实时流与漏洞复测。本仓库为 Autumn-27/ARTEX v0.3.15 的自维护分支。README 明确声明仅供本地学习与研究，禁止对线上系统实际测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 Eino ADK 的 goals/planner/worker/mainagent/retester 多 Agent 协同
- 资产图+探索图双图架构，支持资产覆盖度统计与力导向覆盖图
- 内嵌 SQLite 零外部数据库依赖，go:embed 单二进制交付
- StealthCDP 浏览器工具链与 MCP 客户端（Streamable HTTP/SSE/stdio）

## 适用场景

- 在本地隔离环境中研究 AI Agent 驱动的自动化渗透流程
- 搭建个人资产图并跟踪任务探索链路与测试覆盖度
- 阅读源码学习多 Agent 编排与工具审批门设计

## 场景标签

`多智能体` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L3: **AI 自主渗透测试系统**
> L28: |**双图事件驱动探索**|基于 **CloudWeGo Eino ADK** 构建 `goals` / `planner` / `worker` / `mainagent` / `retester` 多 Agent 协同；资产图
> L30: |**StealthCDP 与 MCP `2026-07-28`**|内置低痕迹浏览器工具链 **StealthCDP**（无 WebDriver、零 `Runtime.enable`、穿透开/闭 Shadow DOM 与 OOP

## 星数曲线

```mermaid
xychart-beta
    title "jaykwok/ARTEX 星数(近 24 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 111 --> 234
    line [121, 128, 133, 134, 138, 144, 147, 150, 154, 158, 160, 170, 177, 178, 181, 187, 194, 199, 201, 208, 210, 216, 222, 224]
```

2026-11-20 121 → 2026-12-19 224（+103）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `7ab1d3f1cb41` · [字段定义](../../DATASET.md)*
