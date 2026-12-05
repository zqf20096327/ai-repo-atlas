# localixai/localix-cli

⭐ 371 · Rust · MIT · 推送 2026-12-04 · [GitHub](https://github.com/localixai/localix-cli) · [官网](https://cli.localix.ai) · 组织维护

**给开发者用的终端/编辑器/CI 轻量编码 Agent CLI**

一个低于 4 MB 的单一 Rust 二进制 CLI（llx），在循环中以五个工具（bash、apply_patch、ask、agents、jobs）读写文件、运行检查并修复代码。可通过 ChatGPT 登录、OpenRouter、任意 key 或本地模型（Ollama、LM Studio）接入 200+ 提供方的 1,000+ 模型。默认在系统沙箱内运行命令，仅写项目目录且不联网。支持 ACP 协议接入 Zed/VS Code 编辑器，提供 Agent Plugins 格式的插件系统（skills/MCP/hooks），并可通过 GitHub Action 在 CI 中以结构化退出码运行有界任务。仅支持 macOS 和 Linux。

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

- 单一 Rust 二进制，低于 4 MB，终端内渲染 diff、表格与公式
- 接入 200+ 提供方 1,000+ 模型，含 Ollama/LM Studio 本地模型
- 默认沙箱：仅写项目内文件（不含 .git）、不联网，越界需确认
- ACP 协议接入编辑器；GitHub Action 在 CI 运行并给出分支退出码

## 适用场景

- 在终端里让 Agent 定位并修复失败的测试
- 把 llx acp 配置到 Zed/VS Code 作为外部编码 Agent
- 在 CI 流水线中用 llx exec 执行限定任务并按退出码分支
- 在 Claude Code/Codex 等其他 Agent 中调用 llx 作为子任务助手

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  A lightweight coding agent for your terminal, editor and CI
> L59: llx is a model in a loop over five tools: `bash`, `apply_patch`, `ask`, `agents` and `jobs`. It reads, searches and

## 星数曲线

```mermaid
xychart-beta
    title "localixai/localix-cli 星数(近 8 点)"
    x-axis ["2026-11-13", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-12-02", "2026-12-03", "2026-12-05"]
    y-axis "stars" 0 --> 407
    line [4, 368, 369, 368, 369, 370, 371, 371]
```

2026-11-13 4 → 2026-12-05 371（+367）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `a52b51cd5da1` · [字段定义](../../DATASET.md)*
