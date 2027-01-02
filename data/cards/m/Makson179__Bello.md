# Makson179/Bello

⭐ 449 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/Makson179/Bello) · 个人维护

**以多模型团队方式运行 coding agent 以提升用量与降低成本**

Bello 将用户的编码任务交由一组模型组成的团队执行，各模型在其原生 harness 中运行，只承担与其匹配的工作；声明支持 Codex、Claude Code、Antigravity、OpenCode 与 Pi。机制包括：coder 在项目副本中写代码、supervisor 在编码时拦截风险命令、reviewer 对照任务检查结果、adversary 攻击通过项；同时压缩测试日志输出（40 KB 输入压缩至 4 KB）并并行执行测试与构建。安装为两条命令（pipx 安装 + doctor 检查），doctor 可询问是否向 Codex 与 Claude Code 添加插件。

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

- 多 agent 团队分工：coder/supervisor/reviewer/adversary 各司其职
- 日志压缩：40 KB 测试日志输出压缩至 4 KB
- Smart Execution 并行执行测试与构建，README 附自测数据
- doctor 命令可向 Codex 与 Claude Code 安装插件

## 适用场景

- 在现有编码 agent 订阅下用同样额度完成更多任务
- 让多个模型并行工作并互相检查代码结果
- 减少测试日志与轮询等待带来的开销

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L1: Bello. We claim you have no idea what your model can do. It suffers from an inefficient setup: reads junk logs, wait
> L9:  0px)" type="video/mp4" srcset="../bello/docs/readme/img/small/feed-02-agents-light.avif"> Each model gets an effici
> L13:  0px)" type="video/mp4" srcset="../bello/docs/readme/img/install/small/i-top.avif"> Install: two commands.

## 星数曲线

```mermaid
xychart-beta
    title "Makson179/Bello 星数(近 11 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-21", "2026-12-25", "2026-12-27", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 448 --> 454
    line [451, 452, 453, 452, 451, 450, 449, 450, 451, 449, 449]
```

2026-12-04 451 → 2027-01-02 449（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `806005080484` · [字段定义](../../DATASET.md)*
