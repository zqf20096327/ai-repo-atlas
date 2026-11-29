# kukucaiCndy/Corum-Harness

⭐ 109 · TypeScript · Apache-2.0 · 推送 2026-11-27 · [GitHub](https://github.com/kukucaiCndy/Corum-Harness) · 个人维护 · 中文 README

**基于 DeepSeek Harness 底座的桌面版 Agent 软件**

将 DeepSeek Harness Agent 运行时产品化为可直接使用的桌面应用：dsh 内核 + Electron 承载层 + 38 个自研插件 + 默认配置，继承底座的 context 管理、工具系统、LLM 适配、会话存储与 subagent 机制。提供多 Agent 编排（子 Agent 在独立 git worktree 工作并自动集成）、只读指挥者带队的指挥模式、Agent 预设与三档独立模型路由、记忆底座、MCP 集成与技能库，编程场景落地为 Monaco 编辑器 + 文件树 + 终端工作台。open core 模式：任务模式开源，项目模式闭源独立维护。当前早期开发阶段，打包链路仅面向 macOS Apple Silicon。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多 Agent 编排：orchestrate 声明式 fan-out，子 Agent 独立 git worktree 工作并自动集成
- 指挥模式：指挥者恒只读，子 Agent 报告视为主张、验收亲自看 diff
- Cordis 插件框架支持不修改宿主源码的第三方插件（dsh.bundle 形态）
- MCP 服务管理、技能库、记忆底座与 Ollama 本地 provider 支持

## 适用场景

- 在桌面端使用编程助手完成多 Agent 协作的编码任务
- 通过 MCP 与技能库扩展 Agent 工具能力
- 用脚手架 SDK 开发并分发 Corum 第三方插件
- 配置本地 Ollama 模型离线运行 Agent

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L6:  通用 Agent 软件 ——把 agent loop、工具系统、多 Agent 编排、记忆、技能打包成开箱即用的产品，
> L20: Corum Harness 把 DeepSeek Harness 从一个 **Agent 运行时**，扩展成一个**可直接使用的 Agent 产品**：
> L27: 本项目的价值集中在**把 Agent 能力做成可直接使用的产品**——编程助手是最先落地的场景。

## 星数曲线

```mermaid
xychart-beta
    title "kukucaiCndy/Corum-Harness 星数(近 14 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-30", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 87 --> 111
    line [93, 94, 95, 97, 98, 89, 101, 102, 103, 104, 106, 107, 109, 109]
```

2026-10-27 93 → 2026-11-29 109（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `8130814ef308` · [字段定义](../../DATASET.md)*
