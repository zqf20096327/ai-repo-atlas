# adongwanai/learn-workbuddy

⭐ 601 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/adongwanai/learn-workbuddy) · 组织维护 · 中文 README

**面向开发者的 24 章桌面 AI Agent Harness 教程**

以 Clean-room 方式复刻 WorkBuddy 架构的开源 Python 教学仓库：24 章每章一份 code.py 与架构图，覆盖 Agent Loop、工具分发、权限 hook、Electron 分层与 sidecar、会话管理、模型路由、JSONL 轨迹、五层记忆系统、上下文压缩、MCP 连接器、审计沙盒等机制。附标准库实现的最小 harness（mini_workbuddy）与 verify.py 校验脚本。全部章节支持离线 --demo 模式无需 API key，在线运行通过 --provider 参数切换 DeepSeek/Anthropic/OpenAI。非产品源码，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 24 章、每章只新增一个机制，各带 code.py 与图示
- 离线 mock provider，无 key 可跑全部 demo
- mini_workbuddy 最小 harness 含 REST + ACP-like JSON-RPC server
- Provider Adapter 将 DeepSeek/Anthropic/OpenAI 工具调用形状归一

## 适用场景

- 系统学习桌面 Agent 的六层架构与工程实现
- 离线跑通 harness 全链路后再接真实模型评测
- 理解记忆系统、上下文压缩与审计沙盒的设计方法

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L4: **一份开源教学蓝图 — 不是产品源码，是可以跑的 Agent 工程课。**
> L20:  📚 24章 从 agent loop 到审计沙盒
> L40: **这个仓库把这些问题拆成 24 课。每一课只新增一个机制，每一课都有一份 `code.py` 和一张图。**

## 星数曲线

```mermaid
xychart-beta
    title "adongwanai/learn-workbuddy 星数(近 26 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 545 --> 605
    line [550, 556, 560, 561, 562, 563, 567, 570, 572, 575, 577, 579, 582, 584, 585, 587, 589, 592, 593, 596, 598, 599, 598, 599, 600, 600]
```

2026-11-25 550 → 2026-12-24 600（+50）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `378db4433c74` · [字段定义](../../DATASET.md)*
