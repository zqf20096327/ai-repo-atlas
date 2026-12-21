# epicsagas/epic-harness

⭐ 23 · Rust · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/epicsagas/epic-harness) · [官网](https://epicsagas.github.io/epic-harness/) · 组织维护

**给编码 agent 加自进化技能与自动管线的 Claude Code 插件**

以插件形式运行于 Claude Code 等编码 agent 宿主的工具集：将 30+ 命令整合为 3 个命令与 25 个按上下文自动触发的技能（TDD、调试、安全、性能、文档等），并提供 /orbit 自主管线（spec→go→check→ship→evolve），从需求到 PR 端到端执行。核心机制为 evolve 循环：会话结束后对工具调用做三轴评分、按 9 类失败分类检测模式（重复错误、fix_then_break 等），据此生成新技能供下次会话加载。配套 harness-mem MCP 服务器、Web 仪表盘与匿名遥测（可关闭）。安装方式含各宿主插件市场及 Homebrew/cargo/安装脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 25 个按上下文自动触发的技能，覆盖 TDD、安全审计、性能、漏洞扫描等
- /orbit 自主管线：需求澄清到 PR 与 CI 一条命令完成
- evolve 引擎基于失败模式分析自动生成新技能
- Web 仪表盘实时展示评测分数、管线与进化状态

## 适用场景

- 用自然语言需求一键生成实现、测试与 PR
- 让编码 agent 从历史失败中沉淀可复用技能
- 团队通过 .epic/team.md 统一 agent 协作约定
- 在仪表盘监控多 agent 运行与技能进化状态

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L20: A Claude Code plugin that **consolidates 30+ commands into 3 commands + 25 auto-trigger skills**, and **evolves new
> L78: epic-harness ships as a **plugin** — skills, hooks, and the `harness-mem` MCP server are loaded directly from the p
> L131: Prerequisites: **Git**. Source/binary installs also need the Rust toolchain.

## 星数曲线

```mermaid
xychart-beta
    title "epicsagas/epic-harness 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-11-26", "2026-11-30", "2026-12-17", "2026-12-21"]
    y-axis "stars" 19 --> 24
    line [20, 21, 22, 23, 23]
```

2026-11-22 20 → 2026-12-21 23（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `9c17a79c89f3` · [字段定义](../../DATASET.md)*
