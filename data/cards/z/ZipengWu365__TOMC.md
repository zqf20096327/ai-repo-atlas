# ZipengWu365/TOMC

⭐ 264 · Python · MIT · 推送 2026-11-28 · [GitHub](https://github.com/ZipengWu365/TOMC) · [官网](https://github.com/ZipengWu365/TOMC) · 个人维护 · 中文 README

**为 MCP 客户端提供上下文压缩与任务记忆的服务器**

以 MCP 服务器形式运行的上下文压缩与任务记忆工具：从用户交给它的历史记录中提取事实的最新取值并附出处行，提供 prepare_context/recall_memory/remember_memory 等接口；通过 Claude Code 插件、Codex 安装包或通用 MCP 接入流程供各类客户端使用。默认保留 80%（10K token 内）至 60%（1M）的历史，词面匹配机制可能漏掉改写式更新。自带离线核查（make reproduce）、tomc doctor 诊断与数据擦除命令；论文尚未公开，部分客户端未在真机核验。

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

- prepare_context 压缩历史并保留事实最新取值及出处行
- 通过 Claude Code 插件、Codex 安装包或 MCP 接入 Cursor/TRAE/WorkBuddy 等客户端
- 离线核查可复现（make reproduce）且无需模型调用
- 本地 SQLite 存储（~/.tomc/memory.sqlite3）及擦除命令

## 适用场景

- 让 AI 编码助手跨会话记住项目决策的最新版本
- 压缩长项目聊天历史以减少请求输入
- 在不同 MCP 客户端间迁移并保留已存笔记

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: ZipengWu365/TOMC MCP server
> L23: 1. **It does not shrink the chat your assistant is already having.** Claude Code and Codex manage their own chat. T

## 星数曲线

```mermaid
xychart-beta
    title "ZipengWu365/TOMC 星数(近 7 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-30", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-29"]
    y-axis "stars" 198 --> 272
    line [264, 265, 266, 264, 204, 264, 264]
```

2026-10-27 264 → 2026-11-29 264（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `140ed1e79187` · [字段定义](../../DATASET.md)*
