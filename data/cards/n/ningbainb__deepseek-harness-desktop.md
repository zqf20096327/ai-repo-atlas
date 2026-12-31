# ningbainb/deepseek-harness-desktop

⭐ 1,010 · JavaScript · BSD-3-Clause · 推送 2026-12-29 · [GitHub](https://github.com/ningbainb/deepseek-harness-desktop) · [官网](https://1521003.xyz/) · 个人维护 · 中文 README

**面向开发者的 DeepSeek Harness 桌面 AI 编程工作台**

基于官方 DSH 内核的社区开源桌面工作台，以 Electron 打包，提供 AI 对话、代码修改、项目文件管理、Git 操作、任务看板与插件扩展。桌面宿主统一管理本地 DSH Runtime、Node.js、Git 等依赖，安装后无需手动准备环境。内置本机记忆、Pilot 定时/触发式工作流、Skills 与插件市场、多助手协作（Codex、Gemini CLI 等）、SSH 远程开发、手机远程控制、QQ Bot 接入及用量看板。按 BSD-3-Clause 许可发布，提供 Windows/macOS/Linux 安装包，macOS/Linux 为未签名预览版。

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

- 安装包含 DSH、pnpm、MinGit 等依赖，开箱即用无需手动装 Node.js 或 Git
- 任务看板可将任务交给 DSH Agent Session 执行，支持定时与目录/网页变化触发
- Skills 与插件生态：DSH Skills、项目 Skills、Agents Skills、插件市场
- SSH/SFTP/Web Terminal、手机远程控制与 QQ Bot 接入

## 适用场景

- 在同一桌面应用中完成 AI 对话、代码修改与 Git 操作
- 用定时和触发式任务自动化周期性开发与维护工作
- 通过 SSH 或手机远程连接本机 Agent 工作环境
- 让 QQ 私聊群聊与本机 Harness 联动

## 场景标签

`编码 Agent` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: DeepSeek Harness Desktop 是基于官方 DSH 的社区开源桌面工作台，用于对话、项目、本机记忆、插件和任务自动化。
> L311: 桌面版直接运行 DeepSeek Harness Web Surface，并由桌面宿主管理本地 DSH Runtime。
> L243: 无需手动准备 Node.js、Git、pnpm 或 DSH Runtime，桌面端会统一管理所需组件与运行环境。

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `4ef2fc140ca6` · [字段定义](../../DATASET.md)*
