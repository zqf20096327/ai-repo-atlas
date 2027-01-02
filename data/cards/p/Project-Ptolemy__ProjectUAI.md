# Project-Ptolemy/ProjectUAI

⭐ 51 · Lua · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Project-Ptolemy/ProjectUAI) · [官网](https://project-ptolemy.github.io/ProjectUAI/) · 个人维护

**运行在 Roblox 内的通用 AI agent 工作区，支持自选模型**

一个嵌入 Roblox 客户端的开源 AI 工作区：用户接入自选的 OpenAI 兼容 provider 或本地服务后，可在游戏内对话、检查游戏状态、编写脚本并运行工具。提供主密码加密、工具权限模式（Ask first/Allow everything）、子 agent 委派、Markdown 知识库（Master Vault）、微目标任务管理、对话组织与导出、代码工作区，以及通过本地桥接支持 MCP 与 Obsidian。通过 executor 加载发布的 Lua 客户端运行，不自动添加任何 provider，API key 由用户提供。MIT 许可。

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

- 通过 loadstring 在 Roblox executor 内加载运行，可独立使用或嵌入宿主脚本
- BYOK：接入任意 OpenAI 兼容服务或本地服务器，不自动添加 provider
- 工具权限分级（Read only/Ask first/Full access）与子 agent 委派
- 本地 Markdown 知识库 Master Vault 与可选本地桥接（MCP、Obsidian、浏览器 Cowork）

## 适用场景

- 在 Roblox 内与自选模型对话并让 agent 检查、操作游戏环境
- 让子 agent 在受限权限下代为执行自动化任务
- 在游戏内建立可搜索的项目技术知识库
- 在 Roblox 中编写和管理带语法检查的脚本

## 场景标签

`AI 助手` `知识库管理` · 领域:对话与助手

## 证据(README 行号)

> L6: An open-source AI workspace inside Roblox: chat with your chosen model, inspect
> L7: the game, build scripts, and run tools. Use it on its own or embed it in a host script.
> L21: 2. Open **Providers**, add a service from the library, and select a model.

## 星数曲线

```mermaid
xychart-beta
    title "Project-Ptolemy/ProjectUAI 星数(近 9 点)"
    x-axis ["2026-12-04", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-24", "2026-12-25", "2026-12-26", "2027-01-02"]
    y-axis "stars" 40 --> 52
    line [41, 42, 44, 43, 44, 48, 50, 51, 51]
```

2026-12-04 41 → 2027-01-02 51（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `77681104b939` · [字段定义](../../DATASET.md)*
