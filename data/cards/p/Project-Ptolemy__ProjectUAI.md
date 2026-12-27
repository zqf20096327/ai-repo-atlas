# Project-Ptolemy/ProjectUAI

⭐ 51 · Lua · MIT · 推送 2026-12-26 · [GitHub](https://github.com/Project-Ptolemy/ProjectUAI) · [官网](https://project-ptolemy.github.io/ProjectUAI/) · 个人维护

**在 Roblox 客户端内运行的通用 AI agent 工作区**

一个嵌入 Roblox 执行器运行的开源 AI 工作区，提供对话、游戏状态检查、脚本构建与工具执行，采用 Claude Code 式 agent 循环。用户自行添加 OpenAI 兼容或自定义端点的服务（BYOK，不自动添加 provider），可配置每分钟请求限额与工具权限模式（默认 Allow everything，可选 Ask first）。附带 Master Vault 本地知识库、micro-goals 任务管理、子代理、UI mods 与可选本地桥（浏览器 Cowork、MCP、Obsidian）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Claude Code 式 agent 循环，通过原生工具检查并操作 Roblox 环境
- 自带 API key 接入任意 OpenAI 兼容服务或自定义端点
- 工具权限模式与子代理权限继承（Read only / Full access）
- 可选本地桥提供 MCP 访问、CLI 路由与 Obsidian vault 支持

## 适用场景

- 在 Roblox 内用自选模型对话并自动执行游戏内操作
- 沉淀可搜索的技术配方与项目笔记到本地知识库
- 通过子代理或脚本工作区分解并推进构建目标

## 场景标签

`编码 Agent` `知识库管理` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L6: An open-source AI workspace inside Roblox: chat with your chosen model, inspect
> L24: **No provider is added automatically.** Choose a hosted service, an available free

## 星数曲线

```mermaid
xychart-beta
    title "Project-Ptolemy/ProjectUAI 星数(近 11 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-03", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 39 --> 52
    line [41, 40, 41, 42, 44, 43, 44, 48, 50, 51, 51]
```

2026-11-28 41 → 2026-12-27 51（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `41f7a95c2f17` · [字段定义](../../DATASET.md)*
