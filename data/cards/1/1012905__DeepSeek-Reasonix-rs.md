# 1012905/DeepSeek-Reasonix-rs

⭐ 18 · Rust · GPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/1012905/DeepSeek-Reasonix-rs) · [官网](https://1012905.github.io/DeepSeek-Reasonix-rs/) · 个人维护 · 中文 README

**开源 AI 编程 agent：读项目、改文件、跑命令与测试**

用 Rust + Vue + Tauri 重写的 Reasonix，是一个本地运行的 AI 编程助手：用户用自然语言描述任务，程序读取代码、编辑文件并运行命令与测试，每步可按权限级别询问或自主执行，被编辑的文件可按会话轮次回滚（不覆盖 git 历史）。模型由用户自配：内置 DeepSeek 预设，任意 OpenAI 兼容端点填一个配置项即可，模型费用直接付给提供商。提供桌面应用（Studio）、终端/TUI、浏览器界面和 ACP 主机四种使用方式；插件经 MCP 与 Extension Protocol v2 扩展，也可作为 DeepSeek Harness 的子 agent。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 桌面/终端/浏览器/ACP 四种形态共用同一本地引擎
- 逐调用权限级别与计划模式，禁止规则始终生效
- 文件级回滚：编辑前自动保存，不触及 git 历史
- DeepSeek 预设 + OpenAI 兼容端点配置接入，MCP 插件扩展

## 适用场景

- 让 agent 在项目里按计划模式执行重构并逐步确认
- 通过 ACP 把 Reasonix 接入编辑器或 DeepSeek Harness 作为子 agent
- 需要本地运行、自带模型的编码助手以直接向模型提供商付费

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L18:  Open source · GPLv3 · runs on your computer, model
> L32: Reasonix is an open-source AI coding assistant. The program runs on your computer; the AI model is a service you co
> L107: - **Multi-model & composable.** DeepSeek ships as a preset; any

## 星数曲线

```mermaid
xychart-beta
    title "1012905/DeepSeek-Reasonix-rs 星数(近 9 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-04", "2026-12-05", "2026-12-14", "2026-12-19", "2026-12-22", "2026-12-24", "2026-12-27"]
    y-axis "stars" 10 --> 20
    line [11, 12, 13, 14, 15, 18, 19, 18, 18]
```

2026-11-28 11 → 2026-12-27 18（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `7ce149ac1c3c` · [字段定义](../../DATASET.md)*
