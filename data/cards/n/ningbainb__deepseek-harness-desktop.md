# ningbainb/deepseek-harness-desktop

⭐ 1,004 · JavaScript · BSD-3-Clause · 推送 2026-12-23 · [GitHub](https://github.com/ningbainb/deepseek-harness-desktop) · [官网](https://1521003.xyz/) · 个人维护 · 中文 README

**基于 DeepSeek Harness 的开源 AI 编程桌面工作台**

一个封装官方 DSH（DeepSeek Harness）运行时的 Electron 桌面工作台，安装包内置 Node.js、DSH、pnpm 与 MinGit，无需单独准备运行环境。核心功能覆盖 AI 对话与代码修改、文件浏览编辑、Git/SCM 操作、任务看板与定时自动化、Skills 与插件市场、SSH/Web Terminal/SFTP 远程开发、手机远程控制、QQ Bot 接入、Token 用量看板。提供本机记忆管理、Pilot 触发式工作流、Browser Use 与 Computer Use 智能操控（逐次审批），以及多主题皮肤与鲸鱼娘桌宠。Windows 为正式版，macOS arm64 与 Linux x64 为未签名预览版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 安装包内置 DSH 运行时、Node.js、pnpm 与 MinGit，开箱即用
- 任务看板交由 DSH Agent Session 执行，支持定时与目录/网页变化触发
- SSH、Web Terminal、SFTP、手机远程与 QQ Bot 接入
- Browser Use / Computer Use 智能操控，操作需逐次确认

## 适用场景

- 在一个桌面应用中完成 AI 对话、代码修改与 Git 操作
- 用任务看板管理周期性开发、维护和自动化工作
- 通过 SSH 或手机远程连接本机 Harness 工作环境
- 查看多模型用量、费用与上下文占用统计

## 场景标签

`编码 Agent` `AI 助手` `工作流自动化` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: DeepSeek Harness Desktop 是基于官方 DSH 的社区开源桌面工作台，用于对话、项目、本机记忆、插件和任务自动化。
> L311: 桌面版直接运行 DeepSeek Harness Web Surface，并由桌面宿主管理本地 DSH Runtime。
> L313: 在同一个窗口中即可完成 AI 对话、代码修改、文件管理、Git 操作、任务执行、模型切换和插件扩展。

## 星数曲线

```mermaid
xychart-beta
    title "ningbainb/deepseek-harness-desktop 星数(近 21 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 949 --> 1010
    line [954, 957, 962, 964, 968, 974, 977, 979, 981, 983, 986, 988, 990, 993, 994, 995, 998, 1003, 1005, 1003, 1004]
```

2026-11-25 954 → 2026-12-24 1,004（+50）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `5baa225a7b37` · [字段定义](../../DATASET.md)*
