# frankbria/ralph-claude-code

⭐ 9,750 · Shell · MIT · 推送 2026-12-19 · [GitHub](https://github.com/frankbria/ralph-claude-code) · 个人维护

**为 Claude Code 提供自主开发循环：带退出检测与限流**

基于 Geoffrey Huntley 技术的 Claude Code 自主开发循环实现：让 Claude Code 持续迭代改进项目直至完成，内置双重退出条件（完成指标+显式 EXIT_SIGNAL）、每小时限流（可配置）、熔断器、会话续接、日志轮转、git 备份回滚等安全机制。以 bash 脚本形式安装为全局命令，提供安装、设置、导入、监控等一组 CLI 工具，并支持 Docker/E2B 沙箱执行。v1.x 起转向 Claude Code 原生 /goal 的伴随插件，classic 版仅维护修复。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双重退出门：同时要求完成指标与显式 EXIT_SIGNAL 才退出循环
- 限流与熔断：100 次调用/小时、三层 API 限制检测、5 小时限额处理
- 支持 GitHub Issue / PRD / beads 任务导入与实时监控面板
- Docker 与 E2B 云沙箱隔离执行 Claude Code

## 适用场景

- 让 Claude Code 夜间无人值守地按任务清单持续迭代项目
- 给自主循环加防呆：限流、熔断、卡死检测防止跑飞
- 从 GitHub Issues 批量导入任务驱动开发循环

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L12: > **Autonomous AI development loop with intelligent exit detection and rate limiting**
> L20: Ralph is an implementation of the Geoffrey Huntley's technique for Claude Code that enables continuous autonomous d
> L148: - **Autonomous Development Loop** - Continuously executes Claude Code with your project requirements

## 星数曲线

```mermaid
xychart-beta
    title "frankbria/ralph-claude-code 星数(近 24 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 9738 --> 9753
    line [9740, 9741, 9742, 9739, 9740, 9742, 9740, 9745, 9746, 9748, 9751, 9752, 9751, 9752, 9750, 9748, 9749, 9748, 9750, 9751, 9750, 9751, 9750, 9750]
```

2026-11-26 9,740 → 2026-12-25 9,750（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `e6982550bb72` · [字段定义](../../DATASET.md)*
