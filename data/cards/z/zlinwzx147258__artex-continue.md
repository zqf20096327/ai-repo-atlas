# zlinwzx147258/artex-continue

⭐ 18 · Go · AGPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/zlinwzx147258/artex-continue) · 个人维护 · 中文 README

**7×24 双模式自主多智能体平台：通用工作与授权安全评估**

以零 CGO 单 Go 二进制 + 嵌入式 Next.js 16 UI + PostgreSQL 16+ 构建的自主多智能体平台，在同一内核上运行通用工作模式（软件工程、深度研究、数据分析、长时运维）与授权安全评估模式（8 个安全角色、MITM 取证）。核心机制包括持久化 PostgreSQL 探索 DAG 实现崩溃恢复、无状态事件驱动规划器与并行 worker 池、冷图分层摘要压缩、KV 前缀缓存引擎，以及内置 Mihomo 流量内核与统一出口路由。无需 Docker，原生运行于 Windows 与 Linux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- PostgreSQL 持久化探索 DAG，崩溃后 0 丢弃写入恢复
- 97%–99%+ KV 前缀缓存与会话粘性故障转移
- 双模式（5 个通用角色 + 8 个安全角色）与提示词管理中心
- 内置 Mihomo sidecar 与三态出口路由及冲突检测

## 适用场景

- 让多个智能体长时间自主完成软件工程或深度研究任务
- 在授权范围内执行安全评估并保留流量证据与复测记录
- 通过 /btw 与 steer_work 在运行中干预和提问

## 场景标签

`多智能体` `网络安全` `数据分析` · 领域:Agent 开发

## 证据(README 行号)

> L18: **ARTEX Continue (`artex-continue`)** is an open-source, deeply hardened continuation of the archived **ARTEX** mul
> L53: |**Primary Mission**|**24/7 Autonomous Engineering & Knowledge Work**: software engineering, deep research, data sc
> L54: |**Built-in Agent Roles**|**5 roles**: `general_goals` · `general_planner` · `general_worker` · `general_mainagent`

## 星数曲线

```mermaid
xychart-beta
    title "zlinwzx147258/artex-continue 星数(近 5 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-20", "2026-12-21", "2026-12-26"]
    y-axis "stars" 12 --> 20
    line [13, 18, 19, 18, 18]
```

2026-12-16 13 → 2026-12-26 18（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `41ca354f326e` · [字段定义](../../DATASET.md)*
