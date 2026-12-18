# acryldev/acryl

⭐ 557 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/acryldev/acryl) · [官网](https://acryl.dev) · 组织维护

**让用户用编程 agent 构建插件的 agentic 应用平台**

ACRYL 是构建 agentic 应用的开放平台与框架：应用由 Cordis 插件拼装，每个应用内置 agent，终端用户用自然语言驱动 agent（内置聊天、Claude Code、Codex、Pi）在运行中的应用内增改功能。核心模型由 App、Host、Plugin、Surface、Driver 五个概念组成，用户改动以 Blend 形式作为可版本化层保存、回滚并分享到 GitHub 与商店。应用可运行于桌面（Electron）、Web、CLI-TUI，或部署到 WebBoxes 云端。构建需 Node.js 22.19+、npm 与 git。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 应用由可热插拔的 Cordis 插件拼装，运行中可安装/更新/卸载并回滚
- 内置 agent 驱动构建，支持 Claude Code、Codex、Pi 等 ACP/终端驱动接入
- 用户改动保存为版本化 Blend 层，可分享到商店并随基础版本更新合并
- 同一应用可运行于桌面、Web、CLI-TUI 并部署至 WebBoxes

## 适用场景

- 向客户提供可自行扩展的产品底座，让用户用对话添加功能
- 从商店 Blend 生成应用并保留自己的修改层持续迭代
- 把插件发布为可复用的独立能力供他人应用引用

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L45: Build agentic apps from plugins. Start blank, grow with an agent, share what you make. ACRYL is the open platform a
> L69: 1. **Building blocks, not source code.** Every app is assembled from Cordis plugins: UI, data and actions behind st
> L100: The reusable building blocks of the platform: the framework (`framework/`: `@acryldev/blends`, `@acryldev/create-b

## 星数曲线

```mermaid
xychart-beta
    title "acryldev/acryl 星数(近 21 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 245 --> 585
    line [321, 273, 276, 277, 279, 280, 282, 284, 283, 286, 287, 286, 289, 290, 294, 295, 296, 299, 303, 305, 557]
```

2026-11-19 321 → 2026-12-18 557（+236）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `1f68035d89ea` · [字段定义](../../DATASET.md)*
