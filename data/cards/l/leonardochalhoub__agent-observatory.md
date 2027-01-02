# leonardochalhoub/agent-observatory

⭐ 6 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/leonardochalhoub/agent-observatory) · 个人维护 · 中文 README

**本地仪表盘：查看 Claude Code/Codex agent 的运行、任务、耗时与成本**

基于 Next.js 与 Node 内置 SQLite 的本地仪表盘，读取 Claude Code 与 Codex 的会话数据，将任务拆分为看板列状态，展示每次运行、任务、执行轨迹、耗时与美元成本（FinOps）。数据完全留在本机。运行方式为 git clone、npm ci 安装依赖，依次执行 ingest 摄入、build 构建、start 启动；需要 Node.js 22.13+，被测环境为 Linux（WSL2），Windows 需经 WSL 运行；Orca 为可选组件，macOS 未测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 读取 Claude Code 与 Codex 的本地会话数据生成仪表盘
- 看板按任务状态分列，展示运行、任务与执行轨迹
- 统计耗时与美元成本（FinOps），可重复摄入只读新增内容
- 数据留在本机，附带测试用虚构数据生成器用于试用

## 适用场景

- 本地查看 Claude Code / Codex agent 的任务执行记录
- 按美元成本跟踪 agent 项目的开销
- 团队内对 agent 工作做审计与治理

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L83: **agent-observatory** is a local platform for **Agentic Factory Engineering**. These are not "normal", old-style so
> L91: In one place, you install the Factory, follow each task live and see how long it took, what it would cost in dollar
> L108: - 🤖 **Claude Code or Codex** (they are the sources; without their sessions, the dashboard opens empty): `claude --

## 星数曲线

```mermaid
xychart-beta
    title "leonardochalhoub/agent-observatory 星数(近 4 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 7
    line [3, 4, 6, 6]
```

2026-12-30 3 → 2027-01-02 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `d2c0c4ce9b5d` · [字段定义](../../DATASET.md)*
