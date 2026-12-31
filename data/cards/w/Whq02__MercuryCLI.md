# Whq02/MercuryCLI

⭐ 95 · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/Whq02/MercuryCLI) · [官网](https://mercury-cli.ai) · 个人维护

**终端原生 AI 编码代理 harness：可自选模型供应商**

Mercury CLI 是运行在用户自己 git 仓库中的终端原生 AI 编码代理环境，支持 macOS、Linux、Windows。代理可读写文件、执行 shell 命令、调试测试；用户自选模型供应商与模型并设定权限。内置 24 个供应商家族接入、本地模型连接（Ollama/LM Studio/vLLM/llama.cpp）、会话管理与跨供应商 crewmate 委派、混合 RAG 项目记忆、LSP/AST 编辑与 DAP 调试、无密钥 WebSearch/WebFetch、Whisper 本地语音输入。以 Apache-2.0 开源。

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

- 24 个模型供应商家族接入，聊天中途切换模型
- /localsetup 连接 Ollama、LM Studio、vLLM、llama.cpp 本地模型
- Mneme 混合 RAG 项目记忆（BGE 嵌入 + BM25），默认关闭
- 并行会话与跨供应商 crewmate 委派（git worktree 隔离）

## 适用场景

- 在自己仓库里让代理读写文件、跑命令、调试测试
- 同时登录多家供应商并按任务切换模型
- 本地连接 Ollama/vLLM 等权重运行代理

## 场景标签

`编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7:  A terminal-native environment for AI coding agents in your own git repos (macOS, Linux, Windows).
> L63: - **Model providers, `/llmhost` and `/localsetup`:** keep every provider signed in at once: 24 provider families (O

## 星数曲线

```mermaid
xychart-beta
    title "Whq02/MercuryCLI 星数(近 16 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-25", "2026-12-28", "2026-12-31"]
    y-axis "stars" 28 --> 101
    line [34, 35, 36, 76, 89, 90, 91, 92, 93, 92, 91, 92, 93, 94, 95, 95]
```

2026-12-02 34 → 2026-12-31 95（+61）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `5a133c1e02f2` · [字段定义](../../DATASET.md)*
