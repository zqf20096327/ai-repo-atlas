# stoyan-stoyanov/wavefunction

⭐ 24 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/stoyan-stoyanov/wavefunction) · [官网](https://www.wavefunction.si) · 个人维护

**macOS/Linux 桌面编码 agent：并行子任务与独立桌面**

Tauri 桌面应用，内置编码 agent：每个聊天是独立会话（各自的模型、文件夹与历史），通过 Git worktree 让多个任务并行互不干扰；大任务拆给子聊天 helper 并行执行并汇报。支持 ChatGPT 登录、自有 API key 或本地模型（Ollama/LM Studio）。computer use 在本地 Docker 容器的独立桌面内运行，不接管用户输入；另有定时任务、70+ 连接器、SKILL.md 技能加载与用量统计。需要 Apple Silicon（macOS 11+）；Linux 支持为实验性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多聊天并行 + Git worktree 隔离 + 可中途插话引导任务
- computer use 运行在本地 Docker 容器的独立桌面，不占用用户鼠标键盘
- 支持 ChatGPT 登录、自有 API key、Ollama/LM Studio 本地模型
- 70+ 连接器，兼容 AGENTS.md 与 .agents/.claude/.codex 等技能目录

## 适用场景

- 同时推进多个编码任务而不互相踩踏
- 让 agent 在隔离桌面里操作网页完成事务
- 用本地模型跑编码 agent 保持数据不出本机
- 定时执行如每日晨间 PR 审查等例行任务

## 场景标签

`编码 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L4:  A coding agent for macOS and Linux. Keep chatting while it works on several tasks at once.
> L25: Keep the conversation going. Give it a task, then another, and another. Wavefunction splits the work across subagen
> L63: Sign in with ChatGPT, use your own API keys, or run models on your own computer. Pick a model for each chat and swi

## 星数曲线

```mermaid
xychart-beta
    title "stoyan-stoyanov/wavefunction 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-12-02", "2026-12-13", "2026-12-21"]
    y-axis "stars" 20 --> 25
    line [21, 22, 23, 24, 24]
```

2026-11-22 21 → 2026-12-21 24（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `a4f28e1100f4` · [字段定义](../../DATASET.md)*
