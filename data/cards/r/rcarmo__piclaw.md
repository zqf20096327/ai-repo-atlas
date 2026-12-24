# rcarmo/piclaw

⭐ 941 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/rcarmo/piclaw) · [官网](https://rcarmo.github.io/projects/piclaw/) · 个人维护 · 中文 README

**自托管单用户 AI 工作区：浏览器内使用编码 agent**

基于 Pi Coding Agent 构建的自托管工作区，默认单用户，在同一浏览器窗口内完成 agent 对话、文件编辑、命令执行与结果查看；对话、文件与定时任务跨会话持久化。模型请求转发至用户配置的 provider，含本地 OpenAI 兼容服务器。支持 Docker/AOT 可执行文件/Bun/源码四种部署方式，Web UI 提供三语界面与桌面/移动布局，需自行配置认证与 HTTPS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 浏览器内一体化完成 agent 对话、文件编辑、命令执行与结果检查
- 对话、文件与定时任务持久化，含文件式 Dream memory 与可搜索历史
- 支持 Skills、MCP servers、浏览器自动化与 VNC 远程显示面板
- Docker/AOT/Bun/源码四种部署方式，镜像发布于 GHCR

## 适用场景

- 在浏览器里用编码 agent 创建文件并查看结果
- 本地部署时接入 OpenAI 兼容的本地模型服务器
- 给 agent 安排定时任务并在下次访问时继续工作

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: PiClaw is a self-hosted AI workspace, single-user by default, built on the Pi Coding Agent. Work with an agent, edit
> L55: The web UI guide and tools and skills reference cover the controls and commands. Local model setup is documented in

## 星数曲线

```mermaid
xychart-beta
    title "rcarmo/piclaw 星数(近 15 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-24"]
    y-axis "stars" 921 --> 942
    line [922, 923, 922, 923, 930, 929, 931, 934, 937, 938, 939, 940, 939, 940, 941]
```

2026-11-25 922 → 2026-12-24 941（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `24a68422daca` · [字段定义](../../DATASET.md)*
