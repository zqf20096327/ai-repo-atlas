# MiraWorkspace/Mira-Harness

⭐ 11 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/MiraWorkspace/Mira-Harness) · [官网](https://miraworkspace.github.io) · 组织维护 · 中文 README

**本地优先的 AI 桌面工作台：智能体操作文件/终端/浏览器完成任务**

基于 Electron 的桌面应用，把对话、项目文件树、终端、内置浏览器和工具执行放在同一窗口。用户给出目标后，智能体先生成计划，再调用文件、终端、浏览器、电脑控制等工具逐步执行，涉及改文件或跑命令时需用户审批。支持 OpenAI Completions/Responses 与 Anthropic Messages 协议接入在线服务商，也可仅用本地 Ollama。会话、记忆、运行记录保存在本机 ~/.mira。提供插件市场、Skills、Hooks、MCP 扩展与可定时运行的多步工作流。当前为 beta 版本，提供 macOS arm64 与 Windows x64 安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 智能体计划—工具调用—审批的执行流程，支持子智能体并行
- 支持 OpenAI/Anthropic 协议端点与本地 Ollama，任务级选择模型
- 插件市场安装 Skills/Hooks/MCP，内置 PDF、Office、浏览器、电脑控制插件
- 多步工作流编排与定时运行，保留运行历史与产物

## 适用场景

- 让智能体读取项目会议记录并整理成 Markdown 待办文档
- 梳理代码仓库启动流程，先出计划经确认后再修改
- 把资料提取—报告生成的流程编排成定时工作流
- 不想把数据发给在线服务商，仅用本地模型在本机完成任务

## 场景标签

`多智能体` `GUI 自动化` `工作流自动化` `浏览器自动化` · 领域:Agent 开发

## 证据(README 行号)

> L5: **本地优先的个人 AI 桌面工作台**
> L7: 把对话、项目文件、终端、浏览器和工具执行放进同一个窗口，让 AI 智能体替你完成整理、研究、写作与编程任务。
> L22: 告诉 Mira 你的目标，选择模型与权限，它会先给出计划，再调用文件、终端、浏览器和插件逐步执行。涉及修改文件或运行命令时，由你确认后才继续；整个过程随时可以查看、打断或回到之前的会话接着做。

## 星数曲线

```mermaid
xychart-beta
    title "MiraWorkspace/Mira-Harness 星数(近 3 点)"
    x-axis ["2026-12-20", "2026-12-27", "2026-12-28"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-20 10 → 2026-12-28 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `8344c842ec13` · [字段定义](../../DATASET.md)*
