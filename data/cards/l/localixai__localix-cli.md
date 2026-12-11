# localixai/localix-cli

⭐ 372 · Rust · MIT · 推送 2026-12-06 · [GitHub](https://github.com/localixai/localix-cli) · [官网](https://cli.localix.ai) · 组织维护

**终端/编辑器/CI 通用的轻量编码 agent CLI**

以单个不足 4 MB 的 Rust 二进制发行的编码 agent：在终端循环调用 bash、apply_patch、ask、agents、jobs 五个工具，读写文件、跑测试；通过 ACP 接入 Zed、VS Code 等编辑器；llx exec 以单任务形式在 CI/脚本中运行，返回可分支的退出码并支持 GitHub Action。默认在系统沙箱内执行（仅写项目内、不开网络）。支持 ChatGPT 登录、OpenRouter、200+ provider 密钥或本机模型。README 附带与 Claude Code 的同任务对比测量。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 Rust 二进制（<4 MB），支持终端、编辑器（ACP）与 CI 三种运行方式
- 五个工具（bash/apply_patch/ask/agents/jobs）驱动的模型循环，默认系统沙箱隔离
- 接入 200+ provider、1000+ 模型，或本机 Ollama/LM Studio 无需登录
- 插件系统：skills、MCP 服务器（stdio）与 hooks，遵循 Agent Plugins 1.1.0 规范

## 适用场景

- 在终端让 agent 修复失败测试、批量处理代码任务
- 把 llx acp 接入 Zed 或 VS Code 作为外部编码 agent
- 在 CI 中用 llx exec 做 PR 审查、issue 分诊等流水线任务
- 让 Claude Code/Codex 等其他 agent 以子任务方式调用 llx

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5:  A lightweight coding agent for your terminal, editor and CI
> L73: llx is a model in a loop over five tools: `bash`, `apply_patch`, `ask`, `agents` and `jobs`. It reads, searches and
> L76: - **Any model.** 1,000+ models from 200+ providers, and the ones on your own machine; `/model` lists every one you 

## 星数曲线

```mermaid
xychart-beta
    title "localixai/localix-cli 星数(近 9 点)"
    x-axis ["2026-11-13", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-12-02", "2026-12-03", "2026-12-10", "2026-12-11"]
    y-axis "stars" 0 --> 408
    line [4, 368, 369, 368, 369, 370, 371, 372, 372]
```

2026-11-13 4 → 2026-12-11 372（+368）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `72cf56e55517` · [字段定义](../../DATASET.md)*
