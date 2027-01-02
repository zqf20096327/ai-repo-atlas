# yhdmgf/AiVerse

⭐ 60 · Kotlin · GPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/yhdmgf/AiVerse) · [官网](https://aivapp.cn) · 个人维护 · 中文 README

**Android 上的通用 AI Coding Agent，内置 Linux 开发环境**

运行在 Android 的 AI Coding Agent：内置基于 Termux 与 PRoot 的 Alpine Linux 容器与终端，AI Agent 可读写文件、执行 Shell 命令、运行构建工具，在手机本地完成编码到构建；也可改用远程 SSH 服务器作为执行后端。不内置模型、不绑定供应商，用户自行配置 OpenAI/Anthropic/Gemini 协议的模型、密钥与端点。提供子代理并行、四种运行模式、检查点回滚、MCP 工具扩展、Git 可视化集成与插件系统。系统要求 Android 8.0+（API 26），通过官网或 GitHub Releases 下载 APK 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 Termux+PRoot 的 Alpine Linux 容器，本地完成编码到构建；支持远程 SSH 执行后端
- 模型无关：兼容 OpenAI/Anthropic/Gemini 三类协议，支持多 Key 轮换与自定义供应商
- 子代理并行、四种运行模式（BUILD/PLAN/AUTO/EXPERT）、检查点回滚与跨会话记忆
- 插件系统：zip 安装或插件商店，可为 AI 扩展工具、技能、供应商与 MCP 服务器

## 适用场景

- 没有电脑时在手机上完成代码编写、调试与构建
- 把远程服务器上的项目作为移动工作站在手机上操作
- 通过插件和 MCP 为 AI 扩展自定义工具与流程
- 在平板上并排查看对话与代码/终端进行开发

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L30: AiVerse 是运行在 Android 上的通用 AI Coding Agent，把一套完整的 Linux 开发环境装进手机：内置 Alpine Linux 容器与终端，AI Agent 能读写文件、执行 Shell 命令、运行
> L32: 上手无需任何准备：装上 App、在「AI 供应商」配好模型即可直接开发，不用电脑，也不用自己搭建环境。AiVerse 不内置模型、不绑定供应商，支持 OpenAI / Anthropic / Gemini 三类协议与自定义供应商，
> L38: - **AI Agent** — 内置文件读写与编辑、Shell 执行、后台终端、代码与网页搜索、图片识别、待办清单等工具；流式输出并实时渲染 Markdown，长对话自动压缩上下文

## 星数曲线

```mermaid
xychart-beta
    title "yhdmgf/AiVerse 星数(近 16 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 20 --> 61
    line [23, 24, 25, 26, 29, 32, 35, 38, 42, 45, 46, 47, 46, 56, 58, 58]
```

2026-12-03 23 → 2027-01-02 58（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `9cbc8f1f3ce1` · [字段定义](../../DATASET.md)*
