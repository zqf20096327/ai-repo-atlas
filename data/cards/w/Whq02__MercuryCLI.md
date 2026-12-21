# Whq02/MercuryCLI

⭐ 93 · TypeScript · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/Whq02/MercuryCLI) · [官网](https://mercury-cli.ai) · 个人维护 · 中文 README

**终端内的编码 agent 运行环境：读改文件、跑命令、调试测试**

面向开发者自己 git 仓库的终端原生 AI 编码 agent 工具：agent 可读取和编辑文件、运行 shell 命令、逐步执行测试与调试器并检查结果。用户自行选择模型提供方、模型与 agent 权限；支持 24 个 provider 家族接入或本地权重，会话间通过 /handoff 交接上下文与固定规则。提供结构化搜索与改写、LSP 导航、DAP 调试、混合 RAG 项目记忆（BGE 嵌入+BM25）、无头 CLI 与 JSON-RPC/SDK 自动化接口，安装包内置 Node 与 ripgrep，仅另需 git。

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

- 24 个 provider 家族统一登录，可中途切换模型
- 57 语言 tree-sitter 结构化搜索与改写、DAP 调试协议步进
- Mneme 混合 RAG 项目记忆：本地 118 MB BGE 嵌入融合 BM25
- 无头运行 mercury run 与 stdio JSON-RPC runner，附 TS/Python SDK

## 适用场景

- 在自己的 git 仓库里让 agent 读取、编辑代码并跑测试调试
- 同时接入多家模型供应商并按会话切换模型
- 并行跑多个会话并跨供应商委派子任务
- 通过脚本或 SDK 以无头方式批量执行提示词

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7:  A terminal-native environment for AI coding agents in your own git repos (macOS, Linux, Windows).
> L38: An agent reads and edits files, runs shell commands, steps through tests and debuggers and checks the results. You 
> L62: - **Model providers, `/llmhost` and `/localsetup`:** keep every provider signed in at once: 24 provider families (O

## 星数曲线

```mermaid
xychart-beta
    title "Whq02/MercuryCLI 星数(近 16 点)"
    x-axis ["2026-11-22", "2026-11-26", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21"]
    y-axis "stars" 25 --> 99
    line [31, 32, 34, 35, 36, 76, 89, 90, 91, 92, 93, 92, 91, 92, 93, 93]
```

2026-11-22 31 → 2026-12-21 93（+62）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `ddfaa559f47c` · [字段定义](../../DATASET.md)*
