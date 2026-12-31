# crynta/terax-ai

⭐ 9,537 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/crynta/terax-ai) · [官网](https://terax.app) · 个人维护

**面向多 agent 编码的终端优先开发环境，带审查与编辑器**

开源终端优先的 agentic 开发环境（ADE）：可同时运行多个编码 agent（Claude Code、Codex 原样运行），支持 agent 间交接任务，并在终端旁审查代码变更。围绕终端提供代码编辑器、文件浏览器、Git 图与 PR 管理、Web 预览及 BYOK/本地模型助手。基于 Tauri 2、Rust、Solid 2 与 WebGPU 渲染的 libghostty 终端，约 25MB 磁盘占用，无遥测、无需账号。macOS/Windows/Linux 提供安装包，也可从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同时管理多个 Claude Code/Codex 会话，agent 可互相交接任务
- 终端旁逐行审查 agent 变更，可按 hunk 接受/拒绝或回退
- BYOK 多厂商接入及 LM Studio/MLX/Ollama 本地推理
- 原生 libghostty-vt 终端（WebGPU 渲染）+ CodeMirror 6 编辑器

## 适用场景

- 在同一个窗口并行管理多个编码 agent 并跟踪其改动
- 本地/离线环境下用自有 API key 或本地模型运行 AI 助手
- 一站式使用终端、编辑器、Git 图与 PR 审查

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L30: Terax is an open-source terminal for working with several coding agents at once and still knowing what happens in y
> L110: ### AI
> L112: - **BYOK providers:** OpenAI, Anthropic, Google (Gemini), Groq, xAI (Grok), Cerebras, OpenRouter, DeepSeek, Mistra

## 星数曲线

```mermaid
xychart-beta
    title "crynta/terax-ai 星数(近 26 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 9498 --> 9546
    line [9502, 9507, 9505, 9507, 9509, 9508, 9515, 9517, 9516, 9520, 9517, 9519, 9521, 9519, 9522, 9525, 9527, 9530, 9531, 9535, 9540, 9541, 9538, 9542, 9537, 9537]
```

2026-12-02 9,502 → 2026-12-31 9,537（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `b3b007f8df46` · [字段定义](../../DATASET.md)*
