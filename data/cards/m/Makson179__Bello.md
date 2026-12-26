# Makson179/Bello

⭐ 449 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Makson179/Bello) · 个人维护

**为编程 agent 提供多模型协作编排的 CLI 工具**

Bello 是一个 CLI 工具，将用户的编码任务交由一组模型组成的团队执行：coder 在项目副本中写代码、supervisor 拦截有风险的命令、reviewer 核对结果、adversary 攻击通过项。支持在 Codex、Claude Code、Antigravity、OpenCode 和 Pi 中以原生 harness 运行，混合搭配模型并并行执行 agent。附带日志蒸馏（40 KB 压至 4 KB）、Smart Execution 并行测试构建、成本节省报告与运行地图查询。安装仅需 pipx 两条命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 agent 协作：coder/supervisor/reviewer/adversary 互相检查
- 在 Codex、Claude Code、Antigravity、OpenCode、Pi 等原生 harness 中运行
- 日志蒸馏与 Smart Execution 减少模型调用与等待
- 运行地图与成本卡片显示节省金额

## 适用场景

- 用同一订阅额度跑更多编程 agent 任务
- 让多个模型并行工作并互相审查代码结果
- 压缩 agent 日志以降低调用成本

## 场景标签

`多智能体` `编码 Agent` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L1: Bello. We claim you have no idea what your model can do. It suffers from an inefficient setup: it reads junk logs, w
> L9:  0px)" type="video/mp4" srcset="../bello/docs/readme/img/small/feed-02-agents-light.avif"> Each model gets an effici
> L24:  Reads less. Waits less. Log distiller: 40 KB of log in, 4 KB out, nothing rewritten, 22% cheaper. Smart Execution:

## 星数曲线

```mermaid
xychart-beta
    title "Makson179/Bello 星数(近 9 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-21", "2026-12-25", "2026-12-26"]
    y-axis "stars" 444 --> 508
    line [503, 451, 452, 453, 452, 451, 450, 449, 449]
```

2026-11-27 503 → 2026-12-26 449（-54）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `cef8577bc0fe` · [字段定义](../../DATASET.md)*
