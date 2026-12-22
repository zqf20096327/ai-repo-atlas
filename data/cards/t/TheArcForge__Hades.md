# TheArcForge/Hades

⭐ 29 · C# · MIT · 推送 2026-11-23 · [GitHub](https://github.com/TheArcForge/Hades) · 组织维护

**为 Unity 项目构建知识图谱并通过 MCP 提供给编码代理的桌面应用**

面向 MCP 兼容编码代理的桌面应用（macOS 菜单栏 / Windows 托盘，beta）：将 Unity 项目的场景、预制体、脚本、资产及其引用索引为可查询知识图谱，通过本机 7823 端口以 MCP over HTTP 提供 33 个工具，另含 23 个技能、6 个命令、版本可控的项目记忆（Asphodel）与全量操作追踪（Charon）。全部本地运行。适用对象是使用 Claude Code 等 MCP 客户端开发 Unity 项目（游戏、仿真、数字孪生）的开发者。限制：继承关系与调用图不索引，Windows 为 beta，官方仅在 Claude Code 上验证过。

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

- 将 Unity 项目索引为知识图谱，经 MCP 提供 33 个工具
- 提供 23 个技能与 6 个 Claude Code 命令
- 版本可控的 markdown 项目记忆与全量操作追踪
- 读取项目无需 Editor 插件，Unity 插件仅用于编辑器内操作

## 适用场景

- 让代理回答哪些场景/预制体引用了某脚本这类结构性问题
- 改动前分析依赖影响范围
- 为 Unity 项目维护跨会话的项目记忆与规范

## 场景标签

`知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L16: Hades is Unity-aware AI infrastructure for MCP-compatible coding agents — developed against Claude Code, which is s
> L71: Your agent talks to Hades over MCP on `127.0.0.1:7823`. The app indexes your project's structure into the **Graph**

## 星数曲线

```mermaid
xychart-beta
    title "TheArcForge/Hades 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 28 --> 30
    line [29, 29]
```

2026-11-23 29 → 2026-12-22 29（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `8842bc423ce5` · [字段定义](../../DATASET.md)*
