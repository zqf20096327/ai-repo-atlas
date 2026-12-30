# JackalEthen/terax-ai-cn

⭐ 18 · TypeScript · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/JackalEthen/terax-ai-cn) · 个人维护 · 中文 README

**面向开发者的终端优先 AI 原生开发工作区中文汉化版**

Terax 的中文汉化版本，原作者 Crynta，遵循 Apache License 2.0。本体是一款终端优先的 AI 原生开发环境（ADE）：GPU 加速块级终端（多标签、分屏、WSL 工作区）、CodeMirror 6 代码编辑器（内联 AI 补全、编辑差异对比、LSP、Vim 模式）、Git 图谱源码管理、文件资源管理器与网页预览。AI 侧边面板支持自带 API 密钥或指向本地模型端点，提供代理工作流、计划模式、Claude Code 编排。提供 Windows/Linux 共 5 个安装包，无遥测、无需账号。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 集成 AI 代理侧边面板：计划、子代理、TERAX.md 项目记忆、带审批门控的 bash
- 支持 9 家云端提供商及任意 OpenAI 兼容接口，本地可接 LM Studio/MLX/Ollama
- libghostty GPU 加速块级终端，原生 PTY 后端（zsh/bash/pwsh/fish/cmd）
- API 密钥经 keyring 存入系统密钥链，磁盘占用约 7-8 MB，无遥测

## 适用场景

- 在同一个工作区里使用终端、编辑器、Git 与 AI 代理完成日常开发
- 用本地模型端点离线使用 AI 补全与代理工作流
- 中文环境下使用带双语界面的 AI 开发终端
- 在终端中启动并编排 Claude Code 编码代理

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L47: Terax 是一款开源轻量级、终端优先的 AI 原生开发环境 (ADE)，基于 Tauri 2 + Rust 和 SolidJS 2.0 构建。它将原生 PTY 后端与 GPU 加速的块级终端相结合，集成了 AI 代理侧边面板（支
> L112: - **支持的提供商：** OpenAI、Anthropic、Google (Gemini)、Groq、xAI (Grok)、Cerebras、OpenRouter、DeepSeek、Mistral，以及任意 OpenAI 兼容
> L114: - **代理工作流：** 计划、子代理、通过 `TERAX.md` 实现项目记忆、文件读写/编辑/批量编辑/grep/glob、带审批门控的 bash、后台进程

## 星数曲线

```mermaid
xychart-beta
    title "JackalEthen/terax-ai-cn 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-04", "2026-12-30"]
    y-axis "stars" 16 --> 19
    line [17, 18, 18]
```

2026-12-01 17 → 2026-12-30 18（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `70a757182213` · [字段定义](../../DATASET.md)*
