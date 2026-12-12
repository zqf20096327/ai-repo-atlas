# agent0ai/a0-lite

⭐ 4 · Python · NOASSERTION · 推送 2026-12-10 · [GitHub](https://github.com/agent0ai/a0-lite) · [官网](https://agent-zero.ai) · 组织维护

**极简终端 AI 编码 Agent，以单一终端工具运行**

Agent Zero 的精简重建版本：将扩展系统、插件与代码执行重建为一个小型 Agent。核心机制是仅保留终端这一个工具，其余能力通过 SKILL.md / AGENTS.md 与 TypeScript 扩展实现，扩展监听 22 个生命周期事件，全局/文件夹/项目三级配置。无 MCP、无权限提示、零外部依赖、零遥测，空闲内存约 27 MiB。支持通过安装脚本或 PyPI 安装，需 Python 3.12+。README 自述仍在开发中（Work in progress），且插件与 Agent Zero 主项目互不兼容。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单一工具设计：只有终端，其余能力均为 SKILL.md 或扩展点
- 零外部依赖、零遥测，空闲内存约 27 MiB
- TypeScript 扩展监听 22 个生命周期事件，扩展之间可相互扩展
- 全局/文件夹/项目三级配置，就近生效

## 适用场景

- 在终端中让 AI Agent 修复 bug、添加功能、写脚本
- 以最小依赖方式运行一个可定制的编码 Agent
- 基于 SKILL.md 与扩展机制定制自己的 Agent 行为

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L17: The extension system, plugins and code execution of Agent Zero, rebuilt as the smallest agent we can make. Smaller 
> L19: - **One tool: the terminal.** Everything else is a `SKILL.md` or an `AGENTS.md`.


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `5483fee66a9e` · [字段定义](../../DATASET.md)*
