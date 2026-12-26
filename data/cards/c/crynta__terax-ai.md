# crynta/terax-ai

⭐ 9,541 · TypeScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/crynta/terax-ai) · [官网](https://terax.app) · 组织维护 · 中文 README

**给同时使用多个编码 agent 的开发者的终端开发环境**

基于 Tauri 2、Rust 与 Solid 2 构建的终端优先开发环境，约 25MB，无遥测、无账号。核心能力是集中管理 Claude Code 与 Codex 会话：多会话列表、agent 互相派活、变更在终端旁 review、逐行评论回传 agent。外围提供代码编辑器（CodeMirror 6、AI 补全、Vim 模式）、文件浏览器、Git 图形历史与 PR、Web 预览。AI 侧采用 BYOK：多家云服务商 API key 或本地模型端点，密钥存入系统凭据管理器。提供 macOS/Windows/Linux 安装包及源码构建。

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

- 集中管理 Claude Code 与 Codex 会话，支持 agent 互相派活与接管
- 终端旁代码 review：按 turn/分支查看变更，逐行评论发送给 agent
- BYOK 接入多家模型服务商及 LM Studio/MLX/Ollama 本地端点
- 原生 libghostty 终端（WebGPU 渲染）+ Git 图 + PR + Web 预览

## 适用场景

- 在一个窗口同时跑多个编码 agent 并追踪各自改动
- AI 生成代码后逐块审查、评论并回传修改
- 用本地模型端点做离线 AI 补全与助手

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L30: Terax is an open-source terminal for working with several coding agents at once and still knowing what happens in y
> L112: - **BYOK providers:** OpenAI, Anthropic, Google (Gemini), Groq, xAI (Grok), Cerebras, OpenRouter, DeepSeek, Mistra
> L119: ## Install

## 星数曲线

```mermaid
xychart-beta
    title "crynta/terax-ai 星数(近 26 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 9493 --> 9545
    line [9499, 9503, 9497, 9499, 9502, 9507, 9505, 9507, 9509, 9508, 9515, 9517, 9516, 9520, 9517, 9519, 9521, 9519, 9522, 9525, 9527, 9530, 9531, 9535, 9540, 9541]
```

2026-11-27 9,499 → 2026-12-26 9,541（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `de4c251dfec8` · [字段定义](../../DATASET.md)*
