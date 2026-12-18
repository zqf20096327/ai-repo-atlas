# MrLesk/agents-council

⭐ 77 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/MrLesk/agents-council) · [官网](https://agents-council.com) · 个人维护

**在浏览器或命令行中同时运行多个编码 Agent CLI 并比较回答**

一个本地运行的协调工具：在同一界面中启动 Claude Code、Codex 和 Antigravity 三个 Agent CLI，每个 Agent 是独立的交互式进程，使用各自的登录与设置。提供浏览器聊天界面与 CLI 两种入口：ask 命令单次提问后关闭，talk 命令保持多轮对话；支持指定接收者、Agent 间互评一轮、JSON 输出供脚本调用、可选保存本地转录、按聊天设置模型与推理级别。需 Bun 1.4.5+，且需自行安装各 Agent CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同时运行 Claude Code、Codex、Antigravity 三个 Agent CLI 进程
- ask/talk 两种模式，支持管道输入与 --json 供脚本调用
- 浏览器界面提供消息回执、文件附件（每条最多 10 个文件/25MB）、终端查看
- 每题默认 300 秒超时，可用 --timeout 调整

## 适用场景

- 向多个编码 Agent 提同一个问题并对比回答
- 通过脚本以 JSON 方式批量向 Agent 提问
- 在浏览器中集中管理多个 Agent 会话与文件夹访问权限

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: Run Claude Code, Codex and Antigravity together in your browser or from the command line. Ask one question, choose w
> L5: Council runs on your machine. Each agent is a separate interactive process with its own sign-in and settings. The br

## 星数曲线

```mermaid
xychart-beta
    title "MrLesk/agents-council 星数(近 6 点)"
    x-axis ["2026-11-19", "2026-11-28", "2026-12-07", "2026-12-09", "2026-12-16", "2026-12-18"]
    y-axis "stars" 74 --> 79
    line [75, 76, 77, 78, 77, 77]
```

2026-11-19 75 → 2026-12-18 77（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `7eaccbae9c95` · [字段定义](../../DATASET.md)*
