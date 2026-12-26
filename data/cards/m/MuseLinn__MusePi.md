# MuseLinn/MusePi

⭐ 23 · TypeScript · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/MuseLinn/MusePi) · [官网](https://muselinn.github.io/MusePi/) · 组织维护 · 中文 README

**面向开发者的桌面优先 AI 编程助手：Electron 工作台+TUI/CLI+守护进程**

MusePi 将编码 agent、Electron 桌面工作台、终端 UI 与远程客户端组合在一起：桌面端提供可编辑文件工作区、review 工具、托管浏览器与 Cordis 插件能力中心，agent 引擎支持多模型提供方与路由、并行子代理、会话记忆、LSP/DAP 集成，以及文件/搜索/shell/浏览器/图像/语音/记忆等工具集。提供macOS/Windows/Linux 安装包、Android APK、脚本与 npm 安装；从源码构建需要 Bun 1.5.0+，预编译二进制自带运行时。项目 fork 自 pi 并独立版本化，另提供 GitHub @musepi Runner 在 Issue/PR 上代为执行任务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 桌面工作台：Monaco 编辑、Git/PR 面板、托管浏览器与 Cordis 插件能力中心
- agent 引擎：多模型路由、并行子代理、会话记忆、LSP/DAP、ACP
- 多形态交付：Electron GUI、TUI/CLI、daemon 服务、Android 客户端
- GitHub @musepi Runner：Issue/PR 评论触发任务并可回交本地 worktree

## 适用场景

- 在桌面工作台里让 agent 读写代码并审查改动
- 在终端/SSH 场景通过 TUI/CLI 使用同一 agent
- 在 GitHub Issue/PR 上 @musepi 指派任务并回迁本地

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L21: MusePi combines a coding agent, an Electron workbench, a terminal UI, and remote clients. The desktop app includes 
> L75: - **Agent workspace:** session history and branching, provider-qualified model selection, slash commands, shell com
> L87: - Multiple model providers and routing controls; LSP and DAP integration; parallel subagents; session memory; ACP; 

## 星数曲线

```mermaid
xychart-beta
    title "MuseLinn/MusePi 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-26"]
    y-axis "stars" 20 --> 24
    line [21, 22, 23, 22, 23, 23]
```

2026-11-27 21 → 2026-12-26 23（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `9fe4217a2911` · [字段定义](../../DATASET.md)*
