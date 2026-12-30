# localixai/localix-cli

⭐ 474 · Rust · MIT · 推送 2026-12-29 · [GitHub](https://github.com/localixai/localix-cli) · [官网](https://localix.ai/cli) · 组织维护 · 中文 README

**终端/编辑器/CI 通用的 Rust 编码 agent CLI**

基于 Rust 的编码 agent 命令行工具，单一二进制（5-7 MB），无后台守护进程。通过模型循环调用 bash、apply_patch、agents 等工具读写代码与运行检查；可在终端交互、经 ACP 协议接入 Zed/VS Code/Neovim 等编辑器、在 GitHub Actions/GitLab CI 中做 PR 审查与 issue 分诊。支持 ChatGPT 登录、OpenRouter、models.dev 目录中的 provider 及本地服务器（Ollama/LM Studio/llama-server）。默认沙箱运行命令且无网络；Windows 无沙箱改为逐条确认。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 agent 并行：每个 agent 为同一进程线程，各增约 1 MB 内存
- 支持 ACP v1/v2 协议接入 Zed、VS Code、Neovim、Emacs
- 内置 GitHub Action 与容器镜像用于 PR/MR 审查，密钥与命令环境隔离
- 默认 OS 沙箱且无网络，Windows 下逐条确认命令

## 适用场景

- 在终端用自然语言让 agent 修复失败的测试
- 在 CI 中自动审查 PR/MR 并回复 @llx
- 把编辑器（Zed/VS Code/Neovim）接入本地 agent
- 用本地模型服务器（Ollama 等）离线跑编码任务

## 场景标签

`编码 Agent` `代码审查` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5:  A lightweight, high-performance coding agent for your terminal, editor and CI
> L8:  It runs any model you pick, in your terminal, in Zed or VS Code over ACP, or in CI to review pull and merge request
> L86: llx is a model in a loop over five tools: `bash`, `apply_patch`, `ask`, `agents` and `jobs`, and a sixth, `mcp`, wh

## 星数曲线

```mermaid
xychart-beta
    title "localixai/localix-cli 星数(近 12 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-10", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30"]
    y-axis "stars" 359 --> 484
    line [369, 370, 371, 372, 373, 427, 432, 434, 443, 455, 459, 474]
```

2026-12-01 369 → 2026-12-30 474（+105）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `bf6c343e4b06` · [字段定义](../../DATASET.md)*
