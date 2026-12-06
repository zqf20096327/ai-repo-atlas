# Project-Ptolemy/ProjectUAI

⭐ 41 · Lua · MIT · 推送 2026-12-04 · [GitHub](https://github.com/Project-Ptolemy/ProjectUAI) · [官网](https://project-ptolemy.github.io/ProjectUAI/) · 组织维护

**Roblox 内运行的通用 AI Agent 工作区**

运行在 Roblox 客户端内的开源 AI 工作区：通过 loadstring 加载发布客户端，用户自行接入 OpenAI 兼容服务商或自定义端点，执行游戏环境检查、脚本构建与工具调用。提供 Master Vault 知识库、微目标任务分解、子代理委派、代码工作区、MCP/Obsidian 本地桥接等模块。工具权限分只读/确认/完全访问三档，支持按服务商设置每分钟请求限额。4.1.1 版本移除内置社区连接，仅保留用户自配端点；需在支持 loadstring 的执行器中运行。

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

- 在 Roblox 客户端内运行 Claude Code 风格的 Agent 循环
- 用户自行接入 OpenAI 兼容服务商或自定义端点（BYOK）
- Master Vault 本地 Markdown 知识库与微目标任务管理
- 可选本地桥接提供 MCP 访问、浏览器工作区与 Obsidian 支持

## 适用场景

- 在 Roblox 中通过对话让 AI 检查和操作游戏环境
- 构建可复用的 Roblox 脚本与 Bug 修复知识库
- 将 AI 工作区嵌入自己的 Roblox 宿主脚本

## 场景标签

`编码 Agent` `知识库管理` · 领域:编码与开发

## 证据(README 行号)

> L6: An open-source AI workspace inside Roblox: chat with your chosen model, inspect
> L7: the game, build scripts, and run tools. Use it on its own or embed it in a host script.

## 星数曲线

```mermaid
xychart-beta
    title "Project-Ptolemy/ProjectUAI 星数(近 13 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-30", "2026-12-03", "2026-12-06"]
    y-axis "stars" 28 --> 42
    line [29, 33, 32, 33, 36, 37, 38, 39, 40, 41, 40, 41, 41]
```

2026-11-06 29 → 2026-12-06 41（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `33ffb3244158` · [字段定义](../../DATASET.md)*
