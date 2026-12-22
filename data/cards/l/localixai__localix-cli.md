# localixai/localix-cli

⭐ 427 · Rust · MIT · 推送 2026-12-21 · [GitHub](https://github.com/localixai/localix-cli) · [官网](https://cli.localix.ai) · 组织维护

**终端/编辑器/CI 用的 Rust 编码 agent，可切换模型**

Localix CLI（llx）是运行于 macOS 与 Linux 的编码 agent：一个小于 4 MB 的 Rust 单二进制，在终端、通过 ACP 协议接入 Zed/VS Code、或在 CI 中运行，用于修复测试、审查 PR/MR、回答 @llx 等。它以五个工具（bash、apply_patch、ask、agents、jobs）驱动模型循环，默认在 OS 沙箱中无网络执行命令；模型来源支持 ChatGPT 登录、OpenRouter、models.dev 目录中的兼容 provider 及 Ollama 等本地服务器。可通过安装脚本、npm、cargo、Docker 等方式安装。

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

- 单 Rust 二进制 <4 MB，17 ms 启动、24 MB 常驻内存（官方测量数据）
- 默认 OS 沙箱执行且无网络，文件改动经 patch 通道
- 支持终端、ACP 编辑器（Zed/VS Code）与 GitHub Action/GitLab CI 三种运行位置
- 最多六个并行 agent、八个并排会话，支持 MCP 服务器与 Agent Plugins 1.1.0

## 适用场景

- 在 CI 中对 PR/MR 做自动审查与 issue 分诊
- 在终端里让 agent 读代码、跑检查并打补丁修测试
- 在 Zed/VS Code 等编辑器中通过 ACP 接入本地或远程模型
- 让其他编码 agent（如 Claude Code）把子任务卸载给 llx 执行

## 场景标签

`编码 Agent` `代码审查` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5:  A lightweight, high-performance coding agent for your terminal, editor and CI
> L47: llx is a model in a loop over five tools: `bash`, `apply_patch`, `ask`, `agents` and `jobs`. It reads, searches and
> L43: Run `/login` for a ChatGPT sign-in, OpenRouter, or a compatible provider from the `models.dev` catalog (local serve

## 星数曲线

```mermaid
xychart-beta
    title "localixai/localix-cli 星数(近 6 点)"
    x-axis ["2026-11-23", "2026-12-02", "2026-12-03", "2026-12-10", "2026-12-21", "2026-12-22"]
    y-axis "stars" 364 --> 432
    line [369, 370, 371, 372, 373, 427]
```

2026-11-23 369 → 2026-12-22 427（+58）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `94b4f819b922` · [字段定义](../../DATASET.md)*
