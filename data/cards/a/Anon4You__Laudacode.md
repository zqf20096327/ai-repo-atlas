# Anon4You/Laudacode

⭐ 13 · Rust · MIT · 推送 2026-12-11 · [GitHub](https://github.com/Anon4You/Laudacode) · [官网](https://termuxvoid.github.io/tool.html?name=laudacode) · 个人维护

**为 Android Termux 打造的轻量终端 AI 编码代理**

Rust 编写的终端原生 AI 编码代理，Android 优先，单个约 7 MB 二进制，不依赖 Node.js、Electron 与 OpenSSL。支持多步工具循环、并行只读调用、文件编辑、grep/glob 搜索、shell 命令、web 搜索、Git、五个专家子代理、MCP 工具与 LSP 诊断。安全方面提供 PLAN/BUILD/FULL AUTO 三种审批模式、工具级 glob 规则、文件夹信任与 token/成本预算。通过 TermuxVoid 仓库 pkg 安装或安装脚本部署，Linux 有预编译二进制，macOS 需从源码构建（Rust 1.75+）。默认 keyless aitopia 预设即可开跑，可用 OpenAI 兼容环境变量接入自选供应商。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单个约 7 MB Rust 二进制，无 Node.js 与 OpenSSL
- 多步工具循环与 planner/researcher/coder/reviewer/tester 子代理
- PLAN/BUILD/FULL AUTO 三级审批与 per-tool allow/ask/deny 规则
- MCP 工具、LSP 诊断、会话检查点/分支/恢复

## 适用场景

- 在 Android 手机 Termux 上直接跑 AI 编码会话
- 手机或桌面对项目做架构讲解、修测试、提交评审
- 接入自有 OpenAI 兼容供应商（OpenRouter/Ollama 等）在终端写代码

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **A tiny, fast AI coding agent for Termux on Android.**
> L25: Laudacode is a terminal-native AI coding agent built for **Termux on Android**.
> L132: OpenRouter, OpenAI, Groq, DeepSeek, Together, Mistral, xAI, Ollama, LM Studio,

## 星数曲线

```mermaid
xychart-beta
    title "Anon4You/Laudacode 星数(近 4 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-27", "2026-12-29"]
    y-axis "stars" 10 --> 14
    line [11, 12, 13, 13]
```

2026-12-07 11 → 2026-12-29 13（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `bee34802ed94` · [字段定义](../../DATASET.md)*
