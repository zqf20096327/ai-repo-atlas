# Project-Ptolemy/ProjectUAI

⭐ 51 · Lua · MIT · 推送 2026-12-27 · [GitHub](https://github.com/Project-Ptolemy/ProjectUAI) · [官网](https://project-ptolemy.github.io/ProjectUAI/) · 个人维护

**在 Roblox 内运行的通用 AI agent 工作区，接任意 OpenAI 兼容服务**

开源的 Roblox 内 AI 工作区：通过 executor 加载发布客户端，用户在游戏内配置模型服务后可对话、检查游戏状态、生成脚本并运行工具，采用 Claude Code 式 agent 循环。功能包括本地知识库（Master Vault）、微目标任务管理、子代理委托、UI 模组、代码工作区，以及可选的本地桥接（浏览器 Cowork、MCP、Obsidian）。工具调用有权限模式（Allow everything / Ask first），服务限额按 RPM 配置。需 Roblox executor 运行，服务由用户自带 API key。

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

- 在 Roblox 客户端内运行 agent 循环，检查游戏环境并通过原生工具执行操作
- 接入 OpenAI 兼容服务或自定义端点，无内置强制服务，BYOK
- 工具调用权限模式：Allow everything 与 Ask first 审阅
- 本地桥接提供 MCP 访问、浏览器工作区与 Obsidian 支持

## 适用场景

- 在 Roblox 中用 AI 检查并自动化游戏环境操作
- 让 agent 按目标分解微目标并委托子代理执行任务
- 在游戏内构建和维护可搜索的脚本知识库

## 场景标签

`编码 Agent` `Agent 框架` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L6: An open-source AI workspace inside Roblox: chat with your chosen model, inspect
> L7: the game, build scripts, and run tools. Use it on its own or embed it in a host script.
> L21: 2. Open **Providers**, add a service from the library, and select a model.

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `8081a19db196` · [字段定义](../../DATASET.md)*
