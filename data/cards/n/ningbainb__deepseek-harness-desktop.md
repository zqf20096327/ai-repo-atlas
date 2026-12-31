# ningbainb/deepseek-harness-desktop

⭐ 1,010 · JavaScript · BSD-3-Clause · 推送 2026-12-29 · [GitHub](https://github.com/ningbainb/deepseek-harness-desktop) · [官网](https://1521003.xyz/) · 个人维护 · 中文 README

**基于 DeepSeek Harness 的开源 AI 桌面工作台**

社区维护的 Electron 桌面应用，封装官方 DSH Runtime，在 Windows/macOS/Linux 提供 AI 对话、代码修改、Git 操作、文件预览与任务看板的一体化界面。关键机制：桌面宿主统一管理 Node.js/Git/DSH 等运行组件，支持 DSH Skills、插件市场、本机记忆、定时与触发式 Pilot 工作流、SSH/手机远程接入与 QQ Bot 联动；模型经 bai 供应商或第三方 API 接入。macOS/Linux 为未签名预览版，预览版无自动更新。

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

- 封装官方 DSH Runtime，安装包内置 Node.js、Git、pnpm 等组件，开箱即用
- 任务看板将任务交给真实 DSH Agent Session 执行并保存 Task Run 与 Evidence
- 本机记忆管理、Browser Use / Computer Use 智能操控与定时触发工作流
- SSH 面板、手机远程控制、QQ Bot 接入等多端联动方式

## 适用场景

- 在一个桌面应用里完成 AI 对话、代码修改与 Git 操作
- 用定时任务和看板管理周期性开发与维护工作
- 通过 SSH 或手机远程操作本机 Harness 工作区
- 让 QQ 私聊/群聊与本机 Agent 联动

## 场景标签

`GUI 自动化` `工作流自动化` `编码 Agent` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L7: DeepSeek Harness Desktop 是基于官方 DSH 的社区开源桌面工作台，用于对话、项目、本机记忆、插件和任务自动化。
> L101: 支持 Windows 10 / 11 x64、macOS 13+ Apple Silicon arm64 Preview 和 Linux x64 Preview。安装包包含 Node.js 与 DSH。Windows 内置 Gi
> L311: 桌面版直接运行 DeepSeek Harness Web Surface，并由桌面宿主管理本地 DSH Runtime。

## 星数曲线

```mermaid
xychart-beta
    title "ningbainb/deepseek-harness-desktop 星数(近 23 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 960 --> 1014
    line [964, 968, 974, 977, 979, 981, 983, 986, 988, 990, 993, 994, 995, 998, 1003, 1005, 1003, 1004, 1005, 1006, 1005, 1007, 1010]
```

2026-12-01 964 → 2026-12-31 1,010（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `f5f5c15ff615` · [字段定义](../../DATASET.md)*
