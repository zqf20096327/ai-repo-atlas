# Inexplicable-YL/Delion-Bot

⭐ 3 · TypeScript · GPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/Inexplicable-YL/Delion-Bot) · [官网](https://github.com/Inexplicable-YL/delion-bot#readme) · 个人维护 · 中文 README

**本地优先的个人 Agent 桌面工作台，管理项目/文件/任务/邮件**

基于 Electron 与 Pi 构建的本地优先个人 Agent 工作台，无自有账号系统，使用时才连接用户配置的模型或外部应用。Agent 侧提供 QuickJS 沙箱程序化工具调用（PTC）、子 Agent 并行编排、异步后台执行、目标推进、代码审查、会话导出与自动压缩；工作台侧提供 Markdown 笔记、文本文件编辑、Git 改动视图、内置终端与远端服务器项目（SSH）。通过 Composio/Pipedream 连接器接入 Gmail 等应用，支持 MCP。构建需 Node.js 与 Go。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- QuickJS 沙箱中的程序化工具调用（PTC），可保存脚本复用
- 主 Agent 派出上下文独立的子 Agent 并行处理子任务
- SSH 远端项目：Agent 读写与命令直接在服务器执行
- 支持导入第三方 skills 与接入 MCP 服务器

## 适用场景

- 在一个桌面应用里管理项目、文件、笔记并让 Agent 代为操作
- 通过连接器让 Agent 处理 Gmail 等外部应用事务
- 把远端服务器目录作为项目，在本地界面内进行远程开发
- 让 Agent 对工作区或分支做只读代码审查

## 场景标签

`代码审查` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L11: Delion Bot 是基于 Pi 的本地优先个人 Agent 工作台。你可以在一个应用里管理项目、处理文件和使用已连接的应用。应用没有自己的账号系统；只有使用相应功能时，才连接你配置的模型或外部应用。
> L25: Delion Bot Harness 基于 Pi 构建，可以作为一款通用 agent 产品使用，并且 Delion Bot 在 Coding 领域进行了特别加强。

## 星数曲线

```mermaid
xychart-beta
    title "Inexplicable-YL/Delion-Bot 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-19"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-18 3 → 2026-12-19 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `ffbcecbdc124` · [字段定义](../../DATASET.md)*
