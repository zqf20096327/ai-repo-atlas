# PawanOsman/OpenCursor

⭐ 6,054 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/PawanOsman/OpenCursor) · [官网](https://marketplace.visualstudio.com/items?itemName=pkrd.ocursor) · 个人维护

**开源 AI 编码代理：VS Code 扩展与桌面应用双形态**

OpenCursor 是一个开源 AI 编码代理，以 VS Code 扩展和 Electron 桌面应用两种形态交付，共享同一 agent 核心与聊天界面。用户自带模型：账号登录、自有 API key 或本地模型（Ollama/llama.cpp）。代理在工作区内读写文件、搜索代码、运行终端命令，用户可逐文件检查变更并保留或撤销。提供语义代码搜索、文档索引、MCP 服务器与 hooks、子代理、Docker 执行与 Git worktrees 隔离运行。桌面版额外支持远程访问、SSH 会话与可选的桌面控制（默认关闭）。Windows/Linux 提供安装包，无 32 位构建，无自动更新。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双形态交付：VS Code 扩展与 Electron 桌面应用共享同一 agent 核心
- 多 provider 接入：账号登录、API key、自定义端点及本地 Ollama/llama.cpp
- 变更审查机制：逐文件与 hunk 检查，Keep All 或 Undo All
- 语义代码搜索（本地嵌入）与 MCP 服务器、hooks 扩展

## 适用场景

- 在 VS Code 侧边栏与 AI 代理协作完成代码编辑与重构
- 用本地模型在离线环境下运行编码代理
- 多任务并行：桌面版任务列表协调多个代理工作流
- 通过审批模式控制代理可自动执行的操作范围

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L20: **OpenCursor is an open-source AI coding agent.** You bring the model (an account, your own API keys, or a local mo
> L22: It ships in two forms that share the same agent core and the same chat interface:
> L26: |What it is|A sidebar chat inside VS Code (`ocursor`, publisher `pkrd`)|A standalone Electron app (OpenCursor Deskt

## 星数曲线

```mermaid
xychart-beta
    title "PawanOsman/OpenCursor 星数(近 17 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 6047 --> 6059
    line [6050, 6051, 6050, 6048, 6049, 6051, 6053, 6054, 6053, 6052, 6055, 6056, 6057, 6058, 6056, 6055, 6054]
```

2026-12-03 6,050 → 2027-01-01 6,054（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `6a284fb91311` · [字段定义](../../DATASET.md)*
