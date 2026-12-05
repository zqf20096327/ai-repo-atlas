# localixai/localix-cli

⭐ 371 · Rust · MIT · 推送 2026-12-04 · [GitHub](https://github.com/localixai/localix-cli) · [官网](https://cli.localix.ai) · 组织维护

**给开发者在终端/编辑器/CI 里跑编码任务的轻量 agent CLI**

以 Rust 编写、单一二进制小于 4 MB 的命令行编码 agent，命令为 llx。它以"模型在循环中调用五个工具（bash、apply_patch、ask、agents、jobs）"的方式读写代码、运行检查；默认在系统沙箱中执行命令，仅写项目内且不联网。支持 ChatGPT 登录、OpenRouter、200+ 提供商的 API key 或本机模型（Ollama、LM Studio），无需 key。通过 ACP 协议接入 Zed/VS Code 编辑器，提供 llx exec 供 CI/脚本以 JSON Schema 约束输出并按退出码分支，亦提供 GitHub Action 与现成 workflow。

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

- 单一 Rust 二进制（<4 MB），终端内渲染代码、diff、表格与公式
- 五工具循环（bash/apply_patch/ask/agents/jobs）+ 默认系统沙箱（不写 .git、不联网）
- 通过 ACP v1/v2 接入 Zed、VS Code，无需 daemon 或编辑器专用构建
- llx exec 单任务模式支持 JSON Schema 输出与 0-3 退出码，附 GitHub Action

## 适用场景

- 在终端让 agent 修复失败测试或改动文件
- 通过 ACP 在 Zed/VS Code 里使用编码 agent
- 在 GitHub Actions/GitLab CI 里运行有界任务，如 PR 审查、issue 分诊
- 从 Claude Code、Codex 等其他 agent 调用 llx 作为辅助执行器

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5:  A lightweight coding agent for your terminal, editor and CI
> L59: llx is a model in a loop over five tools: `bash`, `apply_patch`, `ask`, `agents` and `jobs`. It reads, searches and
> L63: - **Sandboxed by default.** Commands run in the system's sandbox, which writes only inside your project (never its 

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `2e82ac601dea` · [字段定义](../../DATASET.md)*
