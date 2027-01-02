# YoMosa2009/Yardcat

⭐ 29 · C# · MIT · 推送 2026-12-30 · [GitHub](https://github.com/YoMosa2009/Yardcat) · [官网](https://yomosa2009.github.io/Yardcat/) · 个人维护

**跨平台桌面 AI 工作区：本地/服务器/云运行模型并带可撤销文件编辑 agent**

基于 .NET 10 的原生桌面应用（Windows 用 WPF，Mac/Linux 用 Avalonia，无 Electron），提供三个板块：Chat（附件、网页搜索、沙箱内 Python、Skills/Plugins、@ProjectCanvas 实时页面）、Workplace（多步骤 agent，在指定文件夹内运行命令与编辑文件，支持逐变更一键 Undo、Rewind、逐行 Review、构建检查、/goal 跨运行任务、手机 Remote Control、后台浏览器与 @ComputerUse 桌面操作），以及自定义 MCP 服务器接入。模型可经 llama.cpp 本地跑 GGUF、自建 OpenAI 兼容端点或 Yardcat Cloud/OpenRouter 云端。安装包未签名/未公证，首次运行需手动放行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种模型运行方式：llama.cpp 本地 GGUF、自建 OpenAI 兼容端点、Yardcat Cloud 或 OpenRouter
- Workplace agent 的每次运行列出文件变更并支持一键 Undo 与 Rewind
- 接入自定义 MCP 服务器为 Chat 与 agent 扩展工具
- Chat 内 Python/Java 与 agent 命令在沙箱中运行，越界操作先询问

## 适用场景

- 在自己的电脑上用本地 GGUF 模型聊天和处理文档
- 让 agent 在项目文件夹里执行多步骤任务并随时撤销改动
- 用手机扫码远程跟进 agent 的运行进度并批准步骤
- 接入自己的 OpenAI 兼容服务器或 MCP 工具

## 场景标签

`AI 助手` `编码 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L22: - **Native, not a web wrapper.** C# on .NET 10 (WPF on Windows, Avalonia on Mac and Linux), with no
> L26: - **Your model, your choice.** Use a local GGUF model, your own OpenAI-compatible server, or the
> L54: An agent for work that takes more than one step. It plans, uses tools, checks its own result, and

## 星数曲线

```mermaid
xychart-beta
    title "YoMosa2009/Yardcat 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 27 --> 30
    line [28, 29, 29]
```

2026-12-31 28 → 2027-01-02 29（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `15fec64e7f90` · [字段定义](../../DATASET.md)*
