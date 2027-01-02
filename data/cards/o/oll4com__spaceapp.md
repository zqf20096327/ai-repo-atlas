# oll4com/spaceapp

⭐ 27 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/oll4com/spaceapp) · [官网](https://spaceapp.dev) · 组织维护

**自托管工作区：并行持久运行多个 AI 编码 CLI**

SpaceApp 是一个用 Docker 自托管的 Web 应用，把多个 AI 编码 CLI（Claude Code、Codex、OpenCode、Gemini、Qwen 等 15 种）放进持久化 rooms 中并行运行，会话在切换后保持运行。内置 Nous agent 读取各 pane 进度、执行 /goal 目标并在推送/删除等操作前询问用户；另提供 6 个 copilot 与 3 个 studio 模块（可选）。各 CLI 使用用户自己的账号或 API key 登录，凭据存于 CLI 容器独立卷。安装通过 npm 启动器一行命令完成，提供 up/down/backup/doctor 等运维命令，small 档需 4 CPU、7 GiB RAM。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个 room 可并行运行最多 16 个 AI 编码助手，会话持久保活
- Nous agent 执行 /goal 目标并在发布/删除/第三方操作前询问
- 共享 Space Memory（pgvector）以 3D 图展示各 agent 读写
- CLI 登录凭据存于 CLI 容器独立卷，core 不挂载

## 适用场景

- 在一台自托管机器上同时管理多个 AI 编码 CLI 会话
- 给 Nous 设定隔夜目标，让它持续跑测试并在推送前征求确认
- 为注册的本地仓库开设多个 agent pane 协作开发

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L13: SpaceApp is a web app you run on your own machine with Docker. It replaces a wall of terminal windows with **rooms*
> L31:  🤖 15 AI coding CLIs Run up to 16 AI coding assistants, terminals and tools per room. Rooms stay warm, so their ses
> L94: From `run-spaceapp` 1.2.0 Nous runs on a self-hosted install too: each turn is a headless Claude Code run in `space

## 星数曲线

```mermaid
xychart-beta
    title "oll4com/spaceapp 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-13", "2026-12-16", "2027-01-02"]
    y-axis "stars" 26 --> 32
    line [30, 31, 27, 27]
```

2026-12-04 30 → 2027-01-02 27（-3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `b7ee260ffe3b` · [字段定义](../../DATASET.md)*
