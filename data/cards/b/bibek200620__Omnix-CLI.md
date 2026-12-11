# bibek200620/Omnix-CLI

⭐ 5 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/bibek200620/Omnix-CLI) · [官网](https://www.omni-x.co.in/cli) · 个人维护

**终端 AI 编码代理：从目标生成架构、计划与代码**

一个终端工具，通过多个 AI agent 角色协作：Master Agent 对话并记录项目目标与决策，架构命令生成蓝图，规划命令产出任务与依赖，执行命令实现任务，QA 命令做模型辅助评估，repair 修复问题。工作区状态（蓝图、任务历史、生成产物、对话）存储于 .project/ 目录。Rust 终端 UI 加 Python 引擎构成，模型命令需配置 provider 凭据与各角色模型。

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

- CLI/TUI 双形态，斜杠命令目录自动派生自注册的 Python 命令
- 规划-执行-QA-修复的完整工作流，独立任务可并行执行
- 工作区状态含蓝图、任务历史、生成产物与对话记录
- 生成产物与报告需人工审阅后才应用变更

## 适用场景

- 从一句话目标起步，自动生成架构蓝图与任务计划
- 用终端命令编排多角色 agent 完成编码任务
- 对话式讨论并记录项目目标与技术决策

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Turn a software goal into an architecture, a task plan, generated artifacts,
> L101:     Goal[Build goal] --> Architecture[Generate architecture blueprint]
> L106: Independent ready tasks can run in parallel. QA produces a model-assisted

## 星数曲线

```mermaid
xychart-beta
    title "bibek200620/Omnix-CLI 星数(近 4 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-07 3 → 2026-12-11 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `49669dde2fab` · [字段定义](../../DATASET.md)*
