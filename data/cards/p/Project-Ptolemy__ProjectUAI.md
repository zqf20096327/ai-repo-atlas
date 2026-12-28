# Project-Ptolemy/ProjectUAI

⭐ 51 · Lua · MIT · 推送 2026-12-27 · [GitHub](https://github.com/Project-Ptolemy/ProjectUAI) · [官网](https://project-ptolemy.github.io/ProjectUAI/) · 个人维护

**Roblox 内运行的通用 AI agent 工作区：检查与自动化游戏环境**

嵌入 Roblox 客户端的开源 AI 工作区，提供 Claude Code 风格的 agent 循环：用户选择 OpenAI 兼容服务商或自定义端点接入模型（BYOK，默认不自动添加任何 provider），通过原生工具让模型检查游戏、生成脚本并执行。功能包括本地 Markdown 知识库（Master Vault）、微目标任务分解、子代理权限分级（只读/完全访问）、代码工作区，以及可选的本地桥接（浏览器 Cowork、MCP、Obsidian）。支持工具调用审批模式与按服务商限流。通过 executor 加载发布脚本运行，提供 Windows 桌面端自动发现。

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

- Claude Code 风格 agent 循环，通过原生工具检查与操作 Roblox 环境
- 接入任意 OpenAI 兼容 provider 或自定义端点，BYOK 模式
- 子代理权限分级：Read only / Full access，继承父会话工具范围
- 可选本地桥接：MCP 访问、浏览器 Cowork、Obsidian vault 支持

## 适用场景

- 在 Roblox 内用对话让 AI 生成并执行自动化脚本
- 用 Master Vault 沉淀可搜索的技术知识与修复记录
- 将客户端嵌入宿主脚本为游戏接入 agent 能力

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L6: An open-source AI workspace inside Roblox: chat with your chosen model, inspect
> L17: loadstring(game:HttpGet("https://raw.githubusercontent.com/Project-Ptolemy/ProjectUAI/main/dist/uai.lua"))()

## 星数曲线

```mermaid
xychart-beta
    title "Project-Ptolemy/ProjectUAI 星数(近 11 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-03", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28"]
    y-axis "stars" 39 --> 52
    line [41, 40, 41, 42, 44, 43, 44, 48, 50, 51, 51]
```

2026-11-29 41 → 2026-12-28 51（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `92a16fb7120c` · [字段定义](../../DATASET.md)*
