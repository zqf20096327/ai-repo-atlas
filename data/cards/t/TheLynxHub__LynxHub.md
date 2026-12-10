# TheLynxHub/LynxHub

⭐ 428 · TypeScript · AGPL-3.0 · 推送 2026-12-08 · [GitHub](https://github.com/TheLynxHub/LynxHub) · [官网](https://LynxHub.app) · 个人维护

**给 AI 管理者的可扩展终端/浏览器统一工作台**

面向本地 AI 界面管理者的开源桌面环境（Electron + React + TypeScript）：安装、定位、配置、更新 AI WebUI，提供可视化参数管理、自定义启动命令、启动前自动化、内置终端与浏览器、多标签 multitasking、Git 分支/重置/stash 控制。模块化设计支持开发者编写模块扩展新 AI WebUI，扩展支持运行时动态注入；提供 X64/ARM64 与 Portable 版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一管理多个 AI WebUI：安装、分支切换、更新、参数预设与自定义启动命令
- 模块化架构：开发者可编写模块新增 AI WebUI，扩展通过 Module Federation 运行时注入
- 内置终端（PTY）与浏览器，多实例标签并行，自动检测并启动 WebUI URL
- 跨平台：X64/ARM64（Windows/Linux/macOS）及 Portable 版本

## 适用场景

- 把多个本地 AI WebUI 的安装、启动、参数配置集中到一个工作台
- 在管理 AI 界面的同时切换到内置终端和浏览器操作
- 为团队或社区分发可定制的 AI 界面模块与扩展

## 场景标签

 · 领域:AI 开发管理工具

## 证据(README 行号)

> L16: _An open-source, highly modular environment built for AI power users to configure, manage, and run local AI interfa
> L33:  add new AI WebUIs, complete with pre-set arguments, extensions, commands, etc.
> L37: - **Install, Locate & Configure:** Set up new AI interfaces with options for specific branches, clone depth, and qu

## 星数曲线

```mermaid
xychart-beta
    title "TheLynxHub/LynxHub 星数(近 7 点)"
    x-axis ["2026-11-11", "2026-11-19", "2026-11-21", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-10"]
    y-axis "stars" 425 --> 430
    line [426, 427, 426, 427, 429, 428, 428]
```

2026-11-11 426 → 2026-12-10 428（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `13280451e84b` · [字段定义](../../DATASET.md)*
