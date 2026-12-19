# ningbainb/deepseek-harness-desktop

⭐ 1,003 · JavaScript · BSD-3-Clause · 推送 2026-12-15 · [GitHub](https://github.com/ningbainb/deepseek-harness-desktop) · [官网](https://1521003.xyz/) · 个人维护 · 中文 README

**给开发者的 DeepSeek AI 编程桌面工作台**

基于官方 DSH 的社区开源桌面工作台，用 Electron 封装并随包管理本地 DSH Runtime，免手动安装 Node.js、Git、pnpm。功能覆盖 AI 对话与代码修改、任务看板与定时自动化、本机记忆、Skills/插件生态、Git 图谱与文件预览、SSH 与手机远程控制、用量看板，另含 Browser Use/Computer Use 智能操控与桌宠皮肤等桌面化体验。提供 Windows 安装包、macOS arm64 与 Linux x64 预览版，锁定官方 DSH 版本号。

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

- 随包集成官方 DSH Runtime，安装包内含 Node.js、pnpm 与 MinGit
- 任务看板支持定时、目录/网页变化触发与确认规则
- 支持 SSH/Web Terminal/SFTP 与手机远程控制、QQ Bot 接入
- Browser Use 与 Computer Use 智能操控，操作需逐次审批

## 适用场景

- 在一个桌面应用中完成 AI 对话、代码修改与 Git 操作
- 通过任务看板把周期性开发维护工作交给 Agent 执行
- 通过 SSH 或手机连接本机开发工作环境

## 场景标签

`编码 Agent` `浏览器自动化` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: DeepSeek Harness Desktop 是基于官方 DSH 的社区开源桌面工作台，用于对话、项目、本机记忆、插件和任务自动化。
> L311: 桌面版直接运行 DeepSeek Harness Web Surface，并由桌面宿主管理本地 DSH Runtime。
> L243: 无需手动准备 Node.js、Git、pnpm 或 DSH Runtime，桌面端会统一管理所需组件与运行环境。

## 星数曲线

```mermaid
xychart-beta
    title "ningbainb/deepseek-harness-desktop 星数(近 23 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 935 --> 1009
    line [941, 949, 950, 952, 954, 957, 962, 964, 968, 974, 977, 979, 981, 983, 986, 988, 990, 993, 994, 995, 998, 1003, 1003]
```

2026-11-20 941 → 2026-12-19 1,003（+62）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `7a608ede36b4` · [字段定义](../../DATASET.md)*
