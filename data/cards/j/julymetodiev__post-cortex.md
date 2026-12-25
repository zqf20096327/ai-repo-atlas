# julymetodiev/post-cortex

⭐ 23 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/julymetodiev/post-cortex) · [官网](https://pcx.is) · 个人维护

**AI agent 的持久记忆模块与运行 harness**

Post-Cortex（现为 PCX）将 agent 的决策、修复与学习内容转为类型化记录，构建知识图谱并支持语义与关键词搜索，使下次会话延续上次的知识。pcx harness 以单一二进制托管记忆与其他模块（调度器、webhooks、HTTP、邮件、Telegram、Discord、shell/git 等），并对每次调用做权限检查。可本地运行（brew/二进制）或使用托管服务，通过插件、setup 命令或 MCP/gRPC/REST 接入各类 agent，模块可用 Rust/Python/TypeScript 编写。MIT 许可。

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

- 类型化记录+图谱+语义搜索的 agent 持久记忆
- 单二进制 harness 托管记忆与多个模块，按模块权限检查调用
- 经 Claude Code 插件、pcx setup 或 MCP/gRPC/REST 接入 agent
- 支持 Rust/Python/TypeScript 编写自定义模块

## 适用场景

- 让 agent 会话间保留已学到的知识与决策记录
- agent 与人共享任务看板，高风险决策需人工批准
- 用定时/webhook/事件触发的工作流串联模块工具

## 场景标签

`Agent 记忆` `知识图谱` `语义搜索` · 领域:Agent 开发

## 证据(README 行号)

> L27: **post-cortex** is the memory. What your agent decides, fixes and learns becomes a typed
> L47: - **Your agent**: Claude Code through its plugin; Codex, Cursor, Gemini CLI, OpenCode,

## 星数曲线

```mermaid
xychart-beta
    title "julymetodiev/post-cortex 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-25"]
    y-axis "stars" 21 --> 24
    line [22, 23, 23]
```

2026-11-26 22 → 2026-12-25 23（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `9de0ff9e940b` · [字段定义](../../DATASET.md)*
