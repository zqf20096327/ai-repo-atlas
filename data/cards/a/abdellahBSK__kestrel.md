# abdellahBSK/kestrel

⭐ 9 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/abdellahBSK/kestrel) · 个人维护

**本地运行的 AI agent 监控仪表盘：实时显示状态、成本与卡顿**

本地仪表盘与事件采集工具：agent 通过 JSON 事件（Python 客户端、CLI 或 HTTP）上报动作，Kestrel 聚合展示运行状态、agent 树、token 与成本、待处理的 PR 与问题。以心跳机制判定存活，静默 agent 依次转为 idle/stale/lost。支持从仪表盘停止 agent 或运行，并可设置按 token 或美元计的每日预算上限。零依赖，绑定 127.0.0.1，数据存单个 SQLite 文件，无遥测。面向运行多 agent 任务的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 心跳机制判定 agent 状态：静默转为 idle/stale/lost
- 支持 Claude Code 首方适配器，事件格式适配其他框架
- 本地运行：绑定 127.0.0.1，SQLite 存储，密钥清洗，无遥测
- 仪表盘可停止 agent/运行并强制执行每日 token/美元预算

## 适用场景

- 夜间运行 coding agent 后查看各 run 状态、成本与待审 PR
- 监控多 agent 协作任务中哪个 agent 卡住或失联
- 为 agent 团队设置每日 token 预算并在超限时强制停止

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L21: **Kestrel** is a small local dashboard that answers those questions for every agent on your
> L22: machine, whatever it is built with. Agents report tiny JSON events; Kestrel shows every run live,
> L31: - 🔌 **Works with any agent.** A documented event format, a Python client, a CLI

## 星数曲线

```mermaid
xychart-beta
    title "abdellahBSK/kestrel 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-12", "2026-12-24", "2026-12-26"]
    y-axis "stars" 4 --> 10
    line [5, 6, 8, 9, 9]
```

2026-12-04 5 → 2026-12-26 9（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `1f348f5e92d2` · [字段定义](../../DATASET.md)*
