# dragonked2/alphacode

⭐ 735 · Rust · MIT · 推送 2026-12-04 · [GitHub](https://github.com/dragonked2/alphacode) · [官网](https://alphacli.github.io/) · 个人维护

**终端里的免费 AI 编码 agent：读改代码、跑测试、验证结果**

Rust 编写的终端 AI 编码 agent：理解代码库、规划任务、编辑文件、运行命令与测试、驱动真实 Firefox 会话与桌面应用，并以测试和 diff 审查自我验证后输出报告。工作循环为理解—规划—执行—观察—验证，风险操作需用户许可确认，会话持久化支持重启后恢复。内置免费模型无需 API key 即可启动，也可接入多家模型服务商。提供 Swarm 多 agent 并行、技能/MCP/钩子扩展机制，MIT 许可，支持 Windows/macOS/Linux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置免费模型，无 API key 即可启动
- 40+ 内置工具，覆盖文件、shell、网页、Firefox 与桌面自动化
- Swarm 模式将大目标拆分给并行 agent
- Rust 原生二进制，单会话约 28 MB 内存

## 适用场景

- 在终端中让 agent 修复 bug 并运行测试验证
- 通过 Firefox 自动化测试 Web 应用的表单
- 用 Swarm 模式从架构、安全、测试等角度并行分析项目
- 配合任意编辑器，在项目目录内对话式完成编码任务

## 场景标签

`编码 Agent` `多智能体` `GUI 自动化` · 领域:Agent 开发

## 证据(README 行号)

> L111: **AlphaCode is a free, open-source AI coding agent written in Rust that runs in your terminal.** Instead of only s
> L115: It is an open-source alternative to terminal coding agents such as Claude Code, Codex CLI, Aider, and OpenCode, wi

## 星数曲线

```mermaid
xychart-beta
    title "dragonked2/alphacode 星数(近 26 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 415 --> 764
    line [526, 444, 571, 582, 587, 600, 610, 618, 623, 626, 628, 629, 631, 635, 640, 658, 674, 678, 682, 686, 691, 705, 709, 715, 728, 735]
```

2026-11-02 526 → 2026-12-05 735（+209）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `b2564ed3adb1` · [字段定义](../../DATASET.md)*
