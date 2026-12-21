# zlinwzx147258/artex-continue

⭐ 18 · Go · AGPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/zlinwzx147258/artex-continue) · 个人维护 · 中文 README

**面向 24/7 自主任务与授权安全评估的双模式多智能体平台**

以单个 Go 二进制（内嵌 Next.js UI）加 PostgreSQL 的形式运行的多智能体平台，提供通用自主工作（软件工程、深度研究、数据分析、长时运维）与授权安全评估两种模式，共用一套调度内核。状态以持久化探索 DAG 存于 PostgreSQL，崩溃后可恢复；提供事件驱动无状态 planner 与并行 worker 池、上下文压缩摘要、中途转向与侧问机制、KV 前缀缓存优化与内置 Mihomo 代理内核。原生运行于 Windows/Linux，无需 Docker。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双模式内核：5 个通用角色 + 8 个安全评估角色，13 个内置 prompt 可编辑管理
- PostgreSQL 持久化探索 DAG 与崩溃恢复（磁盘队列暂存写入）
- 多供应商 KV 前缀缓存引擎与会话粘性故障转移
- 内置 Mihomo sidecar 与统一出口路由（mihomo/manual/direct）

## 适用场景

- 让多个 agent 长时间自主完成软件工程或研究任务
- 在授权范围内执行安全评估并留存 HTTP 流量证据
- 需要崩溃后不丢失任务状态的 24/7 智能体运行
- 通过代理内核统一管理 worker 的网络出口

## 场景标签

`多智能体` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L18: **ARTEX Continue (`artex-continue`)** is an open-source, deeply hardened continuation of the archived **ARTEX** mul
> L49: ARTEX Continue runs two purpose-built operating modes on one unified scheduling kernel — with **zero cross-contamin
> L53: |**Primary Mission**|**24/7 Autonomous Engineering & Knowledge Work**: software engineering, deep research, data sc

## 星数曲线

```mermaid
xychart-beta
    title "zlinwzx147258/artex-continue 星数(近 4 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-20", "2026-12-21"]
    y-axis "stars" 12 --> 20
    line [13, 18, 19, 18]
```

2026-12-16 13 → 2026-12-21 18（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `4b298f67c2a1` · [字段定义](../../DATASET.md)*
