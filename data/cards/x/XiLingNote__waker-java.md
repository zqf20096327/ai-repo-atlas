# XiLingNote/waker-java

⭐ 22 · Java · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/XiLingNote/waker-java) · 组织维护 · 中文 README

**面向企业的主动式数字员工平台：值守、审批与协同**

基于 Java 21 虚拟线程、Spring Boot 3.5、AgentScope Java 2.0.5 与 React 19 构建的数字员工平台。核心机制包括：SignalWatcher 信号感知（RSS/Git/Webhook/Diff）配合 Content-Hash 0-Token 去重与 RelevanceGate 价值打分生成主动简报；高危工具调用经 HITL 审批挂起至 Redis AgentStateStore 后人工放行；多员工 DAG 协同强制交叉复核（reviewer==assignee 返回 409）。支持钉钉/飞书/微信 IM 接入、5 层可插拔知识库与 22 个内置 Skills。Docker Compose 一键部署，也可源码运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 主动式事件感知引擎：SignalWatcher + Content-Hash 去重 + RelevanceGate 打分
- 高危工具 HITL 人工审批门禁，挂起上下文经审批后以原 sessionId 恢复
- 多员工 DAG 协同与防自审交叉复核机制
- 钉钉 Stream / 飞书长连接 / 微信 iLink 免公网回调接入

## 适用场景

- 给企业岗位配置数字员工并治理其工具白名单与审批清单
- 定时巡检外部信息源并推送主动简报到 IM
- 高危脚本与文件操作挂起等待人工审批后继续执行
- 编排多数字员工 DAG 任务并交叉审校

## 场景标签

`多智能体` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L3: **面向企业级生产环境的主动式数字员工平台（Enterprise Proactive Digital Employee Platform）**
> L18: > 打通 **外部信号感知 → 0-Token 去重与价值裁判 → 主动简报与 IM 推送 → AG-UI / IM 对话唤醒 → 高危工具 HITL 挂起审批 → 多员工防自审 DAG 协同** 完整生产闭环。
> L33: - 🔔 **主动式事件感知引擎**：内置 `SignalWatcher`（RSS / Atom、Git Releases & Commits、Web 页面 Diff、签名 Webhook）与 `Cron / Once` 定时调度器

## 星数曲线

```mermaid
xychart-beta
    title "XiLingNote/waker-java 星数(近 4 点)"
    x-axis ["2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 6 --> 23
    line [7, 16, 22, 22]
```

2026-12-28 7 → 2027-01-01 22（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `339bf8b5986e` · [字段定义](../../DATASET.md)*
