# ningbainb/deepseek-harness-desktop

⭐ 1,005 · JavaScript · BSD-3-Clause · 推送 2026-12-23 · [GitHub](https://github.com/ningbainb/deepseek-harness-desktop) · [官网](https://1521003.xyz/) · 个人维护 · 中文 README

**基于 DeepSeek Harness 的开源 AI 编程桌面工作台**

社区开发的 Electron 桌面应用，封装官方 DSH Runtime，提供 AI 对话、代码修改、项目文件管理、Git 操作、任务看板与插件/Skills 扩展等功能。内置本机记忆管理、Pilot 定时工作流、Browser Use / Computer Use 智能操控、SSH 远程开发与 QQ Bot 接入。安装包内含 Node.js、Git、pnpm 与 DSH，无需单独准备依赖；Windows 为正式版，macOS arm64 与 Linux x64 为未签名预览版，采用 BSD-3-Clause 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置任务看板，任务交给 DSH Agent Session 执行并记录 Task Run 与 Evidence
- 支持定时、目录变化、网页变化等触发条件的 Pilot 工作流与确认规则
- Browser Use 与 Computer Use 智能操控，操作逐次审批
- SSH 面板、手机远程控制与 QQ Bot 接入

## 适用场景

- 在一个桌面应用里完成 AI 对话、代码修改与 Git 操作
- 配置定时任务让 Agent 周期性处理开发维护工作
- 通过 SSH 或手机连接自己的远程开发环境

## 场景标签

`GUI 自动化` `工作流自动化` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L7: DeepSeek Harness Desktop 是基于官方 DSH 的社区开源桌面工作台，用于对话、项目、本机记忆、插件和任务自动化。
> L311: 桌面版直接运行 DeepSeek Harness Web Surface，并由桌面宿主管理本地 DSH Runtime。
> L249: - AI 对话与代码修改

## 星数曲线

```mermaid
xychart-beta
    title "ningbainb/deepseek-harness-desktop 星数(近 21 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 953 --> 1009
    line [957, 962, 964, 968, 974, 977, 979, 981, 983, 986, 988, 990, 993, 994, 995, 998, 1003, 1005, 1003, 1004, 1005]
```

2026-11-26 957 → 2026-12-25 1,005（+48）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `fcea444e92a0` · [字段定义](../../DATASET.md)*
