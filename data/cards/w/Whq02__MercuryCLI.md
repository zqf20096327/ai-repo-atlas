# Whq02/MercuryCLI

⭐ 91 · TypeScript · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/Whq02/MercuryCLI) · [官网](https://mercury-cli.ai) · 个人维护

**终端原生的 AI 编码 agent 运行环境，含调试与多模型**

面向开发者在其自有 git 仓库中运行 AI 编码 agent 的终端环境：agent 可读取与修改文件、执行 shell 命令、单步运行测试与调试器并检查结果。支持同时登录 85 个模型供应商并在会话中切换模型，可并行运行多个会话、跨供应商委派 crewmate，会话间通过 handoff 笔记传递上下文。内置 LSP、57 语言 tree-sitter 结构化搜索/改写、DAP 调试、混合 RAG 项目记忆（本地 BGE 嵌入+BM25）与 headless JSON-RPC 自动化接口。发布档自带 Node 与 ripgrep，仅要求单独安装 git。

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

- 85 个模型供应商登录与 /model、/localsetup、/llmhost 切换托管
- LSP 导航、57 语言 tree-sitter 结构化搜索与改写、DAP 调试器
- Mneme 混合 RAG 项目记忆：本地 BGE 嵌入+BM25+会话 handoff
- 并行会话、git worktree 隔离的跨供应商 crewmate 委派

## 适用场景

- 在自己的 git 仓库里让 agent 读写代码、跑测试并调试
- 同时接入多家模型供应商并在会话中切换模型
- 用 Ollama/vLLM 等本地推理后端运行编码 agent
- 通过 headless CLI 与 SDK 把 agent 集成进自动化流程

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7:  A terminal-native environment for AI coding agents in your own git repos (macOS, Linux, Windows).
> L62: - **85 model providers, `/llmhost` and `/localsetup`:** keep all 85 providers signed in at once, 24 provider famili

## 星数曲线

```mermaid
xychart-beta
    title "Whq02/MercuryCLI 星数(近 13 点)"
    x-axis ["2026-11-18", "2026-11-26", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 25 --> 99
    line [31, 32, 34, 35, 36, 76, 89, 90, 91, 92, 93, 92, 91]
```

2026-11-18 31 → 2026-12-17 91（+60）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `c11092597adf` · [字段定义](../../DATASET.md)*
