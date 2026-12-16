# atte500/TeDDy

⭐ 35 · Python · AGPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/atte500/TeDDy) · [官网](https://pypi.org/project/teddy-cli) · 个人维护

**本地优先的软件工程 harness：用 TDD 流程约束编码 agent**

TeDDy 是一个面向软件工程全生命周期的编码 agent harness，以 CLI/TUI 形式运行。它将 TDD、六边形架构、迭代增量交付等实践嵌入 agent 工作流，通过 Pathfinder、Architect、Prototyper、Developer、Debugger、Assistant 等专职 agent 按 Markdown 文档驱动的阶段流程协作。全流程本地运行，无云依赖与遥测；提示词、模板、治理规则均为可定制的本地 Markdown 文件。需 Python 3.11+，通过 uv/pip 安装，提供 YouTube 视频演示与付费咨询。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以 Markdown 文档为界面的 SDLC 流程（specs、架构契约、垂直切片）
- 多专职 agent 流水线：Pathfinder/Architect/Prototyper/Developer/Debugger/Assistant
- 会话不可变历史记录，agent 意图与实际执行可追溯、可脚本解析
- .teddyignore 上下文过滤与 justfile 命令自动化

## 适用场景

- 在 agent 编码流程中强制执行测试先行的 TDD 周期
- 用本地 Markdown 文件全程掌控 agent 的工作流与提示词
- 需要 agent 行为可审计、可追溯的工程团队

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L1: TeDDy: The opinionated software engineering harness - Because you should own the means of development
> L48: 2. **Local-first architecture.** Inspired by the UNIX philosophy of small, sharp tools, TeDDy runs entirely inside 
> L65: Instead of winging the process on the go or taking the shortest path to generate code, agents follow a structured d

## 星数曲线

```mermaid
xychart-beta
    title "atte500/TeDDy 星数(近 12 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-12-02", "2026-12-07", "2026-12-12", "2026-12-15", "2026-12-16"]
    y-axis "stars" 8 --> 37
    line [10, 22, 25, 27, 29, 30, 31, 32, 33, 34, 35, 35]
```

2026-11-17 10 → 2026-12-16 35（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `6ae35de49115` · [字段定义](../../DATASET.md)*
