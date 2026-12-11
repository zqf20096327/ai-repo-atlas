# edgeclaw-chat/edgeclaw

⭐ 5 · C · MIT · 推送 2026-12-09 · [GitHub](https://github.com/edgeclaw-chat/edgeclaw) · 个人维护

**给终端用户的单文件 AI Agent：并发任务、管道与全屏 TUI**

以 C/C++ 编写、发布为单个静态二进制的终端 AI Agent，用于处理本地文件、shell 命令与定时任务。每条消息成为一个任务：支持队列、后台运行、用管道符将前一任务输出传给下一任务、fork 会话分支。带全屏 TUI 与内嵌工作区，提供会话保存恢复、可复用 prompt/skill、MCP 服务器工具接入与沙箱路径权限控制。运行需配置 OpenAI 兼容 Chat Completions 端点、API key 与支持 tool calling 的模型；不支持 NFS/SMB/FUSE/virtiofs 工作区。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单静态二进制，无需 Node.js/Python 等运行时
- 任务管道（`|`）、后台（`&`）、顺序（`;`）与 `/task fork` 分支
- 通过用户级 mcp.json 接入 Streamable HTTP/stdio MCP 服务器工具
- `/sandbox list` 展示可写、只读与拒绝路径的访问控制

## 适用场景

- 在一个终端里并行跑多个 AI 任务并继续输入
- 把上一个任务的输出通过管道传给下一个任务串成工作流
- 保存会话后重启并恢复未完成的任务
- 接入自有 MCP 工具服务器扩展 Agent 能力

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L15: EdgeClaw is an open-source terminal AI agent for working with local files, shell commands
> L56: - An API key, an **OpenAI-compatible Chat Completions endpoint**, and a model that supports
> L19: It ships as a single binary with a full-screen TUI and an embedded workspace. Release

## 星数曲线

```mermaid
xychart-beta
    title "edgeclaw-chat/edgeclaw 星数(近 4 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-10", "2026-12-11"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-06 3 → 2026-12-11 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `c17b7cd64127` · [字段定义](../../DATASET.md)*
