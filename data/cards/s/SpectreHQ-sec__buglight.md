# SpectreHQ-sec/buglight

⭐ 5 · Python · AGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/SpectreHQ-sec/buglight) · 个人维护

**本地运行的 LLM 驱动漏洞挖掘工作台：自动侦察并出具带证据的报告**

以 pip 安装的本地安全测试工作台：事件驱动 planner 生成探索意图，worker 对授权范围内目标执行，结果落入资产与探索两张关联图，发现附带完整路径与线缆级验证证据。提供 CLI、MCP server 与 Web UI 三种入口，共享同一工具调度；每个项目一个文件夹与 SQLite 存储。scope.toml 作为授权边界，项目默认不持任何凭据，凭据集中在全局 0600 配置文件。需 Python 3.12+，仅限授权测试使用，许可为 AGPL-3.0-only。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- planner/worker 事件驱动引擎，产出带 wire 验证与人工 triage 双轴的 findings
- CLI、Web UI、MCP server 三入口共享同一套工具与调度
- scope.toml 即授权边界：范围外请求直接拒绝
- 项目级数据隔离：每项目独立 SQLite 存储，凭据仅在全局配置

## 适用场景

- 在 bug bounty 项目授权范围内自动化探索与验证漏洞
- 通过 MCP 将挖掘工具接入自己的 agent 工作流
- 为每个项目维护独立的范围、账号与发现存储
- 渲染或导出含 CVSS 评分的漏洞报告

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3:  A local, pip-installable bug-hunting workbench. Point it at a target in scope -
> L4:  the planner/worker engine hunts, proves what it finds, and writes up each bug
> L19: The method: an event-driven planner emits exploration intents, workers execute them

## 星数曲线

```mermaid
xychart-beta
    title "SpectreHQ-sec/buglight 星数(近 4 点)"
    x-axis ["2026-12-10", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-10 3 → 2026-12-17 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `8468e07ae498` · [字段定义](../../DATASET.md)*
