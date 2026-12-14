# Omnix-hq/Omnix-CLI

⭐ 6 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/Omnix-hq/Omnix-CLI) · [官网](https://www.omni-x.co.in/cli) · 组织维护

**终端里的 AI 编程 agent：把目标变成架构、计划与产物**

以 Rust 终端 UI 加 Python 引擎形式运行的命令行工具，围绕软件项目执行 AI 辅助工程流程：从目标生成架构蓝图、规划任务与依赖、并行执行就绪任务、生成产物并做模型辅助的 QA 与修复。工作区状态存于本地 `.project/` 目录，包含蓝图、任务历史、产物与对话。模型相关命令需配置各角色的 provider 凭证（如 OPENAI_API_KEY）；演示模式无需凭证即可运行。原生包仅支持 Apple silicon macOS 与 Linux x86-64（Ubuntu 22.04 基线），需 Python 3.12+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖 init/config/chat/architect/plan/execute/qa/repair/build 的完整命令流水线
- 多角色模型配置（master 等角色可分别指定 provider 与模型）
- 独立任务可并行执行，产物与报告在应用变更前保存供审查
- 原生 Rust TUI 加可脚本化命令，`--json` 输出便于脚本集成

## 适用场景

- 在终端里从一句话目标生成架构蓝图和任务计划
- 让 agent 实现代码并运行 QA 与修复流程
- 通过链接 Omnix 工作区发布任务与决策记录

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Turn a software goal into an architecture, a task plan, generated artifacts,
> L93: require provider credentials and a model for each role they use. For example,
> L121: blueprints, task history, generated artifacts, and conversations. Master chat uses

## 星数曲线

```mermaid
xychart-beta
    title "Omnix-hq/Omnix-CLI 星数(近 2 点)"
    x-axis ["2026-12-13", "2026-12-14"]
    y-axis "stars" 5 --> 7
    line [6, 6]
```

2026-12-13 6 → 2026-12-14 6（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `0443155bcb31` · [字段定义](../../DATASET.md)*
