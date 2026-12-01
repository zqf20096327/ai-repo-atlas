# localixai/localix-cli

⭐ 369 · Rust · MIT · 推送 2026-11-29 · [GitHub](https://github.com/localixai/localix-cli) · [官网](https://cli.localix.ai) · 组织维护

**终端/编辑器/CI 通用的轻量编码 agent CLI**

以单个 4 MB 以内 Rust 二进制分发的终端编码 agent，命令为 llx。围绕五个工具（bash、apply_patch、ask、agents、jobs）循环调用模型完成读代码、跑测试、打补丁；默认在系统沙箱内执行且不联网。接入方式包括 ChatGPT 登录、OpenRouter、200+ provider 的 API key 或本机模型（Ollama、LM Studio）。可通过 ACP 连接 Zed/VS Code 编辑器，提供 llx exec 供 CI 管道按退出码分支，另有 GitHub Action 与 Claude Code/Codex 等调用方式。官方基准表与 Claude Code 对同一任务做了同条件测量。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单个 Rust 二进制小于 4 MB，五工具循环（bash/apply_patch/ask/agents/jobs）
- 1,000+ 模型来自 200+ provider，支持本机 Ollama/LM Studio 无需密钥
- 默认系统沙箱：仅写项目目录、不联网，越界先征询
- 提供 ACP 协议接入编辑器与 GitHub Action 的 CI 用法

## 适用场景

- 在终端里让 agent 修复失败测试、打补丁、跑项目检查
- 通过 ACP 把 Zed 或 VS Code 连接到本地编码 agent
- 在 CI 中用 llx exec 执行带退出码和 JSON 输出的有界任务
- 让 Claude Code/Codex 等调用 llx 作为任意模型的辅助 agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7:  One Rust binary under 4 MB. Run it in your terminal, connect it to your editor over ACP, or run bounded tasks in CI
> L58: llx is a model in a loop over five tools: `bash`, `apply_patch`, `ask`, `agents` and `jobs`. It reads, searches and
> L61: - **Any model.** 1,000+ models from 200+ providers, and the ones on your own machine; `/model` lists every one you 

## 星数曲线

```mermaid
xychart-beta
    title "localixai/localix-cli 星数(近 6 点)"
    x-axis ["2026-11-13", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-12-01"]
    y-axis "stars" 0 --> 405
    line [4, 368, 369, 368, 369, 369]
```

2026-11-13 4 → 2026-12-01 369（+365）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `5eb0390ebe35` · [字段定义](../../DATASET.md)*
