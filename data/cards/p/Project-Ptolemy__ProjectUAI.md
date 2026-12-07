# Project-Ptolemy/ProjectUAI

⭐ 41 · Lua · MIT · 推送 2026-12-06 · [GitHub](https://github.com/Project-Ptolemy/ProjectUAI) · [官网](https://project-ptolemy.github.io/ProjectUAI/) · 组织维护

**在 Roblox 内运行的通用 AI agent 工作区**

Project UAI 是嵌入 Roblox 客户端的 AI 工作区：用户接入自选的 OpenAI 兼容 provider 或自定义端点后，可通过原生工具让 AI 检查游戏环境、编写脚本并执行操作。功能包括 Markdown 知识库（Master Vault）、目标拆解（Micro-goals）、子 agent 委派、代码工作区、本地桥接（MCP/Obsidian/浏览器 Cowork）与 UI 定制。发布形态为在 executor 中加载的客户端脚本，需用户自设主密码或选择不加密，4.1.1 起移除内置免费通道，模型服务完全由用户自行添加。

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

- Claude Code 风格的 agent 循环，通过原生工具检查并自动化 Roblox 环境
- 支持任意 OpenAI 兼容 provider 或自定义端点，BYOK 模式不自动添加服务
- 工具权限模式（Allow everything / Ask first / Read only / Full access）与子 agent 作用域继承
- 可选本地桥接提供 MCP、CLI 路由与 Obsidian vault 支持

## 适用场景

- 在 Roblox 内与自选模型对话并自动化游戏环境操作
- 把技术配方、修复记录存成可搜索的本地知识库
- 让子 agent 在受控权限下代办构建或脚本任务

## 场景标签

`编码 Agent` `AI 助手` `知识库管理` · 领域:编码与开发

## 证据(README 行号)

> L6: An open-source AI workspace inside Roblox: chat with your chosen model, inspect
> L7: the game, build scripts, and run tools. Use it on its own or embed it in a host script.

## 星数曲线

```mermaid
xychart-beta
    title "Project-Ptolemy/ProjectUAI 星数(近 13 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-30", "2026-12-03", "2026-12-07"]
    y-axis "stars" 28 --> 42
    line [29, 33, 32, 33, 36, 37, 38, 39, 40, 41, 40, 41, 41]
```

2026-11-07 29 → 2026-12-07 41（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `2cda893bfe60` · [字段定义](../../DATASET.md)*
