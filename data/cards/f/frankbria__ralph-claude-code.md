# frankbria/ralph-claude-code

⭐ 9,752 · Shell · MIT · 推送 2026-12-29 · [GitHub](https://github.com/frankbria/ralph-claude-code) · 个人维护

**给 Claude Code 加自动循环：迭代开发直到任务完成并智能退出**

实现 Geoffrey Huntley 提出的 Ralph 技术，围绕 Claude Code 构建自主开发循环：读取 PROMPT.md 中的项目需求，反复运行 Claude Code 迭代改进项目，通过双条件退出门（至少两次完成指示加当前轮显式 EXIT_SIGNAL）防止过早或无限退出。内置每小时 API 限流、熔断器、会话续接、git 备份分支、Docker/E2B 沙箱执行与 tmux 实时监控。通过 install.sh 全局安装，一次安装多项目复用。v1.0 后转向 Claude Code 原生 /goal 的伴生插件。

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

- 双条件退出门：完成指示与显式 EXIT_SIGNAL 同时满足才退出
- 限流与熔断器：100 次/小时可配置，防止 API 过度使用与失控循环
- Docker 与 E2B 云沙箱执行，支持资源限制与凭证交接
- PRD 与 GitHub issue 导入、git 备份分支与回滚

## 适用场景

- 让 Claude Code 无人值守地持续迭代直到完成一组开发任务
- 为长期重构或修复计划设置安全的自动循环与退出条件
- 导入 GitHub issue 或 PRD 文档驱动自动开发流程

## 场景标签

`编码 Agent` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L19: Ralph is an implementation of the Geoffrey Huntley's technique for Claude Code that enables continuous autonomous d
> L65: - Autonomous Development Loop: Continuously executes Claude Code with your project requirements
> L84: - Docker Sandbox Execution: Run Claude Code in an isolated container with `--sandbox docker` (resource limits, netw

## 星数曲线

```mermaid
xychart-beta
    title "frankbria/ralph-claude-code 星数(近 24 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-30"]
    y-axis "stars" 9738 --> 9754
    line [9742, 9739, 9740, 9742, 9740, 9745, 9746, 9748, 9751, 9752, 9751, 9752, 9750, 9748, 9749, 9748, 9750, 9751, 9750, 9751, 9750, 9753, 9751, 9752]
```

2026-12-01 9,742 → 2026-12-30 9,752（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `a68c3e465066` · [字段定义](../../DATASET.md)*
