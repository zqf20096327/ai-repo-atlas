# AjelixAI/Ajelix-Code

⭐ 5 · Rust · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/AjelixAI/Ajelix-Code) · [官网](https://console.ajelix.com) · 组织维护

**本地优先的 Rust 桌面 AI 编码 Agent，可接本地模型**

基于 Rust 与 Tauri 2 的桌面编码 Agent，直接在本地文件夹上运行，无遥测。默认接入 Ollama、LM Studio、vLLM、llama.cpp 或任意 OpenAI 兼容端点，无需账号；也可选用 Ajelix Cloud。内置多语言 LSP 诊断、SIMD grep/glob、原子 apply_patch、回滚检查点、并行子代理（隔离 git worktree）、MCP 服务器与自定义 agent/插件扩展。提供 Windows 安装包与 Linux .deb/AppImage，macOS 需从源码构建。当前处于 Public Beta。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 支持 Ollama/LM Studio/vLLM/llama.cpp 及任意 OpenAI 兼容 API，按对话或按 agent 切换模型
- 内置 Rust/TS/Python/Go/C#/C++ 等 10 种语言的 LSP 自动诊断
- 并行子代理运行于隔离 git worktree，带 /rewind 一键回滚与 JSONL 运行恢复
- 工作区路径与符号链接隔离、OS 钥匙串存储凭证

## 适用场景

- 在不上传代码的前提下用本地模型完成编码任务
- 在多个本地/云模型间按任务切换的编码工作流
- 需要 MCP、子代理与自定义 agent 的可扩展开发环境

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  Sovereign, local-first AI coding agent — built in Rust.
> L23: AI coding tools shouldn't force you to choose between speed, privacy, and model freedom. **AjelixCode** is a native

## 星数曲线

```mermaid
xychart-beta
    title "AjelixAI/Ajelix-Code 星数(近 4 点)"
    x-axis ["2026-12-16", "2026-12-21", "2026-12-22", "2026-12-24"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-16 3 → 2026-12-24 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `bafe967a09ef` · [字段定义](../../DATASET.md)*
