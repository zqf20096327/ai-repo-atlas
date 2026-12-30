# neomjs/neo-agent-institution

⭐ 14 · JavaScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/neomjs/neo-agent-institution) · [官网](https://neomjs.com/) · 组织维护

**为开发者提供多模型 AI 团队的运营驾驶舱与管理界面**

Agent Institution 是 Neo.mjs 组织开源的 AI agent 团队运营应用：操作者可查看 agent 名册、健康与生命周期状态、任务、记忆、消息与唤醒状态，并通过 Fleet transport 连接的 Brain 服务执行生命周期控制。架构上依赖三个兄弟仓库：neo.mjs 引擎（固定版本包依赖）、neo-agent-brain（内存与协调运行时）、neo-agent-skills（共享工作规范）。浏览器可独立运行但无实际 fleet 状态；完整功能需配置 Brain 部署及各自的 GitHub token、MCP bearer 与 agent 身份。提供 Electron 桌面壳（可选，暂无自动更新）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- fleet 名册含 provider/family 身份、健康、新鲜度与生命周期状态
- 多窗口停靠/弹出面板，基于 SharedWorker 拓扑
- 浏览器 quickstart 需 Node.js 24+，可选 Electron 桌面壳
- 实例/租户切换与带原因的连接状态管理

## 适用场景

- 搭建自有跨模型家族的 AI 维护者团队并集中管理
- 在驾驶舱中查看 agent 团队的健康、任务与记忆状态
- 以人类合并门禁下运行跨家族代码评审流程

## 场景标签

`Agent 框架` `多智能体` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L30: The **Institution** makes that team operable. Agent Institution is the application where an operator
> L41: - `neomjs/neo` — **Body / Engine**: the multi-threaded application
> L72:               ├─ operates   → neo-agent-brain over the Fleet transport

## 星数曲线

```mermaid
xychart-beta
    title "neomjs/neo-agent-institution 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-19", "2026-12-30"]
    y-axis "stars" 12 --> 15
    line [13, 14, 14]
```

2026-12-01 13 → 2026-12-30 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `abc7f481f96e` · [字段定义](../../DATASET.md)*
