# ningbainb/deepseek-harness-desktop

⭐ 983 · JavaScript · BSD-3-Clause · 推送 2026-12-05 · [GitHub](https://github.com/ningbainb/deepseek-harness-desktop) · [官网](https://ningbainb.github.io/deepseek-harness-desktop/) · 个人维护 · 中文 README

**DeepSeek Harness 的开源跨平台桌面工作台客户端**

基于官方 DSH 运行时的 Electron 桌面应用，将 AI 对话、代码修改、Git 操作、任务看板、Skills/插件市场、SSH 远程开发与手机远程控制整合进同一工作台；安装包内含 Node.js、DSH、pnpm、MinGit，免手动配置。支持 Browser Use/Computer Use（逐次审批）、Agent Team 与性价比模式协作、多皮肤与桌宠，遥测默认关闭、凭据存本机。Windows x64 为正式版，macOS arm64 与 Linux x64 为未签名 Preview。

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

- 零配置安装包内置 DSH、Node.js、pnpm、MinGit 与原生依赖
- 任务看板交由真实 DSH Agent Session 执行并记录 Task Run/Evidence
- SSH/Web Terminal/SFTP/端口转发与手机二维码远程控制
- Browser Use 与 Computer Use 智能操控，操作逐次审批

## 适用场景

- 在 Windows 桌面上一站式完成 AI 编程对话与代码修改
- 通过任务看板和定时任务管理周期性开发维护工作
- 用 SSH 或手机远程连接本机 Harness 工作环境
- 按会话选用本机 Gemini/Codex/OpenCode 助手协作

## 场景标签

`GUI 自动化` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L7: DeepSeek Harness Desktop 是基于官方 DSH 的社区开源桌面工作台，用于对话、项目、插件和任务自动化。
> L281: 桌面版直接运行 DeepSeek Harness Web Surface，并由桌面宿主管理本地 DSH Runtime。
> L305: 3.0.9 使用 DSH RC.1 内置的 `llm-pi-ai/openai-codex` 官方授权流程完成 ChatGPT OAuth，并在 Harness 中使用支持的 OpenAI Codex 模型；不再加载会与原生 P

## 星数曲线

```mermaid
xychart-beta
    title "ningbainb/deepseek-harness-desktop 星数(近 22 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 846 --> 995
    line [858, 918, 927, 929, 930, 932, 935, 936, 941, 949, 950, 952, 954, 957, 962, 964, 968, 974, 977, 979, 981, 983]
```

2026-11-07 858 → 2026-12-07 983（+125）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `017175718d12` · [字段定义](../../DATASET.md)*
