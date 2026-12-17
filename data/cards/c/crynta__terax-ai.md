# crynta/terax-ai

⭐ 9,521 · TypeScript · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/crynta/terax-ai) · [官网](https://terax.app) · 个人维护

**给开发者的终端优先 AI 原生开发环境，集成 Agent 面板**

基于 Tauri 2 + Rust 与 Solid 构建的轻量（约 7-8 MB）终端优先 AI 原生开发环境，内置原生 PTY 后端（zsh/bash/pwsh/fish/cmd）、libghostty-vt + WebGPU 渲染（含 WebGL 回退）、CodeMirror 6 代码编辑器、git 图形化版本控制、文件浏览器与本地 dev server 预览面板。AI 部分提供侧边栏 Agent 工作流（计划、子 Agent、TERAX.md 项目记忆、文件读写与需审批的 bash）、内联补全、编辑 diff 逐块接受/拒绝，可接入自有 API key 或本地模型。密钥经 OS keychain 存储，无遥测、无账号。Windows/macOS/Linux 提供安装包，可从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Agent 工作流：计划、子 Agent、项目记忆、需审批的 bash 与文件编辑工具
- BYOK 多 Provider 加 OpenAI 兼容端点，支持 LM Studio/MLX/Ollama 本地推理
- 块式 GPU 加速终端，原生 libghostty-vt 与 WebGPU 渲染
- 可编排 Claude Code：在终端中启动并检查其输出

## 适用场景

- 在终端优先的工作区里用 AI Agent 读写和修改代码
- 接入自己的 API key 或本地模型进行编码辅助
- 用带 git 图的图形面板管理版本控制与分支

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L30: Terax is a lightweight open-source terminal-first AI-native development environment (ADE) built on Tauri 2 + Rust a
> L102: - **Agentic workflow:** plans, sub-agents, project memory via `TERAX.md`, file read / write / edit / multi-edit / 
> L100: - **BYOK providers:** OpenAI, Anthropic, Google (Gemini), Groq, xAI (Grok), Cerebras, OpenRouter, DeepSeek, Mistra

## 星数曲线

```mermaid
xychart-beta
    title "crynta/terax-ai 星数(近 25 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 9470 --> 9525
    line [9474, 9481, 9483, 9485, 9486, 9488, 9491, 9495, 9499, 9503, 9497, 9499, 9502, 9507, 9505, 9507, 9509, 9508, 9515, 9517, 9516, 9520, 9517, 9519, 9521]
```

2026-11-18 9,474 → 2026-12-17 9,521（+47）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `f4696bac3689` · [字段定义](../../DATASET.md)*
