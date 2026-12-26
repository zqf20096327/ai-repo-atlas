# localixai/localix-cli

⭐ 455 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/localixai/localix-cli) · [官网](https://localix.ai/cli) · 组织维护 · 中文 README

**给开发者的终端/编辑器/CI 编码 agent，单 Rust 二进制**

Localix CLI（llx）是一个运行在终端、编辑器和 CI 中的编码 agent：一个 5-6 MB 的 Rust 二进制，无常驻后台进程。核心是模型加六个工具（bash、apply_patch、ask、agents、jobs、mcp），可将独立任务拆给多个线程并行执行，命令默认在 OS 沙箱无网络运行。支持通过 ACP 接入 Zed/VS Code/Neovim/Emacs，提供 GitHub Action 与容器镜像用于 PR/MR 审查、issue 分类和 JSON Schema 输出，密钥在命令环境中剥离。macOS/Linux 支持，Windows 为 beta 且无沙箱。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 Rust 二进制约 5-6 MB，启动 8.2 ms，无常驻守护进程
- 独立任务拆分给同一进程的多个线程并行执行（可关闭）
- 通过 ACP v1/v2 接入 Zed、VS Code、Neovim、Emacs 等编辑器
- GitHub Action 与 ghcr 镜像用于 PR/MR 审查与 @llx 回复

## 适用场景

- 在终端对本地项目发起修复测试、写模块等编码任务
- 在 CI 中自动审查 PR/MR 并输出内联评论
- 在 Zed/VS Code 等编辑器中通过 ACP 使用 agent
- 接 Ollama/LM Studio 等本地服务器离线使用

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5:  A lightweight, high-performance coding agent for your terminal, editor and CI
> L8:  It runs any model you pick, in your terminal, in Zed or VS Code over ACP, or in CI to review pull and merge request
> L93: - **Made for CI.** The same binary reviews pull and merge requests, answers `@llx` in a thread, returns JSON Schema

## 星数曲线

```mermaid
xychart-beta
    title "localixai/localix-cli 星数(近 10 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-03", "2026-12-10", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 361 --> 463
    line [369, 370, 371, 372, 373, 427, 432, 434, 443, 455]
```

2026-11-27 369 → 2026-12-26 455（+86）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `a422acfd95e3` · [字段定义](../../DATASET.md)*
