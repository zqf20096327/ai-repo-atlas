# ZipengWu365/TOMC

⭐ 265 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/ZipengWu365/TOMC) · [官网](https://github.com/ZipengWu365/TOMC) · 个人维护 · 中文 README

**面向 AI 编码助手的 CPU 上下文压缩与任务记忆 MCP 服务器**

以 MCP 服务器形式为 Codex、Claude Code、Cursor 等 AI 编码客户端提供历史上下文压缩与任务记忆：从用户提供的长历史中编译出含最新事实值的压缩上下文，旧值被新值覆盖时只返回最新版本并附来源行；笔记以 SQLite 存于本机。提供 Claude Code 插件、Codex 安装器、任意 MCP 客户端的源码安装路径与 Python API。README 说明其不压缩客户端当前会话、短历史收益有限、匹配为词面而非语义，且部分客户端未经真实环境验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 基于词面匹配的上下文压缩，最新值附带来源行，无法判定时标记 STATE?
- 通过 MCP 协议接入 Codex、Claude Code、Cursor、TRAE、WorkBuddy 等客户端
- 记忆以本地 SQLite（~/.tomc/memory.sqlite3）存储，支持逐条或全部删除
- 提供离线复现脚本（make reproduce）与证据清单，含负面结果

## 适用场景

- 让编码助手记住项目技术选型的最新决定，避免拿到旧版本结论
- 压缩 10K 以上 token 的项目聊天历史以减少请求输入
- 在不同 AI 客户端之间保留并继续使用已保存的任务笔记

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: ZipengWu365/TOMC MCP server
> L13: **After installing, say to your assistant: "Try TOMC Memory".** In a terminal: `tomc try`.

## 星数曲线

```mermaid
xychart-beta
    title "ZipengWu365/TOMC 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-12-05", "2026-12-21"]
    y-axis "stars" 263 --> 266
    line [264, 265, 265]
```

2026-11-22 264 → 2026-12-21 265（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `0ba5fdf8a7f3` · [字段定义](../../DATASET.md)*
