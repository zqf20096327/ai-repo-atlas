# Makson179/Bello

⭐ 449 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Makson179/Bello) · 个人维护

**为开发者编排多模型 coding agent 团队的 CLI 工具**

Bello 以 CLI 形式将单个编码任务交给一组模型组成的团队执行，每个模型在各自的原生 harness（Codex、Claude Code、Antigravity、OpenCode、Pi）中运行并分工：coder 在项目副本中写代码、supervisor 拦截高风险命令、reviewer 对照任务检查结果、adversary 尝试破坏通过的内容。附带日志蒸馏（40 KB 压缩至 4 KB）、并行执行测试与构建的 Smart Execution、成本对比卡片与可查询执行步骤的 run map。安装为两条命令（pipx install bello + bello doctor），功能可按需开关。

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

- 多 agent 协作：coder/supervisor/reviewer/adversary 分工互检
- 支持 Codex、Claude Code、Antigravity、OpenCode、Pi 多种 harness 与混合模型
- Log distiller 压缩工具日志，Smart Execution 并行运行测试与构建
- 运行结束后输出成本对比卡片，可开启日志蒸馏进一步节省

## 适用场景

- 在现有 coding agent 订阅额度内跑更多任务
- 让多模型团队互相审查并拦截高风险命令
- 压缩冗长工具日志并减少不必要的模型调用

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L1: Bello. We claim you have no idea what your model can do. It suffers from an inefficient setup: reads junk logs, wait
> L9:  0px)" type="video/mp4" srcset="../bello/docs/readme/img/small/feed-02-agents-light.avif"> Each model gets an effici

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `bc6d93d32feb` · [字段定义](../../DATASET.md)*
