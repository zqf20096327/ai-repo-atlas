# andreylukin/bough

⭐ 10 · Go · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/andreylukin/bough) · 个人维护

**终端编码 agent：模型写一段程序批量执行工具，而非逐次调用**

Go 编写的终端编码 agent，核心机制为 code mode：模型在 JavaScript 代码块中编写程序，bough 运行后把输出回传模型，patch、bash、子 agent、MCP 工具均为程序内的函数，可在一步内组合与分支。各组件（provider、循环、工具、TUI、web UI、MCP、hooks、skills）皆为 bough.yml 中的插件行，会话中保存即可热更新。提供 TUI、web 控制台与 headless 三种用法；仅支持 macOS/Linux，无 Windows 构建，默认 shell 不沙箱。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- code mode：模型以 JavaScript 程序编排工具调用并按结果分支
- 一切皆插件：provider/工具/UI/MCP/hooks 均为 YAML 行，运行时可换
- session 为 append-only JSONL，支持 resume、搜索与中途换模型
- 从会话日志编译引用可溯源的 LLM wiki，并附 citation 校验命令

## 适用场景

- 在终端里让 agent 修测试、改代码并一步内跑验证
- 用 headless 模式把编码 agent 接入脚本与基准测试
- 把项目会话跑在容器中，按回合快照以便 /undo 回滚文件

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **A terminal coding agent where the model writes one program instead of calling tools one at a time.**
> L15: - **Code mode.** The model acts by writing JavaScript in a ```` ```js ```` block, which bough runs; what it prints 
> L82: bough is closest to Claude Code, opencode and pi, and borrows their conventions on purpose: `AGENTS.md`/`CLAUDE.md`

## 星数曲线

```mermaid
xychart-beta
    title "andreylukin/bough 星数(近 2 点)"
    x-axis ["2026-12-28", "2027-01-01"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-28 10 → 2027-01-01 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `483af238a911` · [字段定义](../../DATASET.md)*
