# earthwalker17/MiniDSH

⭐ 31 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/earthwalker17/MiniDSH) · [官网](https://www.npmjs.com/package/minidsh) · 个人维护

**本地运行的编程 agent harness：终端/网页/桌面三入口**

MiniDSH 是一个在本地机器上运行的编程 agent harness：围绕语言模型提供工具、会话与权限机制，通过终端、Web UI、桌面应用和 headless 命令四种入口使用同一运行时与会话存储。会话以 append-only 日志保存，进程被杀后可 resume 修复并续跑；写操作默认限制在项目文件夹内，越界 shell 命令需逐条批准，并有审计输出。定位为对 DeepSeek Harness 的独立学习性实现，作者自述为实验与学习资源。需要 Node 24+ 与 provider key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四种入口（终端/Web UI/桌面/headless）共用一个运行时与会话日志
- append-only 会话日志：支持 resume 修复、fork 分支与权限审计
- 写操作默认限定项目文件夹，越界命令需展示后批准
- 子 agent 委派且权限不得超出父级上限，支持后台任务

## 适用场景

- 在本地用 agent 编辑文件并运行命令，同时控制权限边界
- 在终端、浏览器与桌面应用之间接续同一个 agent 会话
- 阅读一个完整可读的 agent harness 架构作为学习材料

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L14: MiniDSH is a small coding-agent harness that runs on your own machine: the program around a language model that giv
> L18: - **Software you can use.** A coding agent for a terminal, a browser, a desktop window or a script. It edits files 

## 星数曲线

```mermaid
xychart-beta
    title "earthwalker17/MiniDSH 星数(近 9 点)"
    x-axis ["2026-11-25", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-24"]
    y-axis "stars" 15 --> 32
    line [16, 19, 26, 27, 28, 29, 30, 31, 31]
```

2026-11-25 16 → 2026-12-24 31（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `6a6fb8d708ea` · [字段定义](../../DATASET.md)*
