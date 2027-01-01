# rcarmo/piclaw

⭐ 944 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/rcarmo/piclaw) · [官网](https://rcarmo.github.io/projects/piclaw/) · 个人维护 · 中文 README

**自托管单用户 AI agent 工作区：聊天、编辑、运行命令一体**

基于 Pi Coding Agent 构建的自托管 AI 工作区，默认单用户，在浏览器窗口内与 agent 对话、编辑文件、运行命令并查看结果；对话、文件与定时任务跨会话持久化，模型请求发往用户配置的 provider（含本地 OpenAI 兼容服务器）。提供流式聊天、工作区浏览器、xterm.js 终端、VNC 面板、Skills/MCP 扩展与 Dream 文件记忆等机制。Web UI 支持英/中/日三语。现处于维护模式，活跃开发转移至 Pi Roam。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 浏览器内一体化：agent 对话、CodeMirror 编辑器、xterm.js 终端与结果查看器
- 对话、文件与定时任务持久化，支持 file-based Dream 记忆
- 支持 Skills、MCP servers、浏览器自动化与可选插件（Draw.io、Office 渲染等）
- 提供 Docker、AOT 可执行文件、Bun 与源码四种部署方式

## 适用场景

- 自托管一个可访问本地文件的编码 agent 工作区
- 通过定时任务让 agent 持续处理工作并跨会话延续
- 搭配本地模型服务器在离线环境运行 agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L1: # PiClaw — self-hosted AI workspace
> L10: PiClaw is a self-hosted AI workspace, single-user by default, built on the Pi Coding Agent. Work with an agent, edi
> L52: |Work with an agent|Streaming chat, model selection, live steering, queued follow-ups, separate conversations and `

## 星数曲线

```mermaid
xychart-beta
    title "rcarmo/piclaw 星数(近 13 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-24", "2026-12-30", "2027-01-01"]
    y-axis "stars" 928 --> 945
    line [930, 929, 931, 934, 937, 938, 939, 940, 939, 940, 941, 944, 944]
```

2026-12-03 930 → 2027-01-01 944（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `b5b40c5cc041` · [字段定义](../../DATASET.md)*
