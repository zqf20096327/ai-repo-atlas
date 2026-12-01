# tigicion/dao-code

⭐ 788 · TypeScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/tigicion/dao-code) · [官网](https://www.npmjs.com/package/dao-code) · 个人维护 · 中文 README

**面向 DeepSeek 用户的终端 AI 编程代理（命令 dao）**

终端内的 TypeScript 编程助手：读取/编写代码、运行命令、修复 bug，流式输出推理与工具调用，并通过审批门控制高危操作。围绕 DeepSeek 前缀缓存做工程：会话内保持系统前缀字节稳定、反思层运行在复用缓存的 fork 上，以降低跨会话记忆与自我纠错的 token 成本。提供跨会话 Markdown 文件记忆、自动压缩、shadow-git 检查点、24 个工具、MCP/Skills/Hooks 扩展等机制。面向使用 DeepSeek API 的开发者，中文优先。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 字节稳定前缀 + 缓存复用 fork，评测中聚合缓存命中率 95.8%
- 跨会话记忆以可编辑的 Markdown 文件存储于 ~/.dao/projects/
- 反射层（Challenger/Refocuser/Reply-challenger）在缓存复用 fork 上运行
- 24 个工具、MCP（stdio+HTTP/SSE）、Skills、Hooks、后台子代理

## 适用场景

- 在终端中完成读代码、改代码、跑测试、修 bug 的编程任务
- 长时间自主任务中借助压缩与重聚焦控制目标漂移
- 以可编辑文件管理 AI 助手的偏好与项目上下文

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: > **A terminal coding agent built around cost, experience, and availability** — squeezing the most capability and t
> L14: Dao Code (command `dao`) is a terminal-native AI coding assistant: it reads code, writes code, runs commands, and f

## 星数曲线

```mermaid
xychart-beta
    title "tigicion/dao-code 星数(近 7 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-06", "2026-11-10", "2026-11-12", "2026-11-23", "2026-12-01"]
    y-axis "stars" 785 --> 789
    line [788, 786, 787, 786, 787, 788, 788]
```

2026-10-29 788 → 2026-12-01 788（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `24995c5e18fe` · [字段定义](../../DATASET.md)*
