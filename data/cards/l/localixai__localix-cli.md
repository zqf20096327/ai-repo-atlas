# localixai/localix-cli

⭐ 434 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/localixai/localix-cli) · [官网](https://cli.localix.ai) · 组织维护

**终端/编辑器/CI 用的 Rust 编码 agent CLI**

单个 Rust 二进制（3.8 MB，无后台守护进程）实现的编码 agent，通过五个工具（bash、apply_patch、ask、agents、jobs）在循环中读写代码、运行检查。可在终端交互运行、经 ACP 接入 Zed/VS Code，也可在 CI 中审查 PR/MR、处理 @llx 回复、输出 JSON Schema 结果与退出码。默认沙箱运行命令；模型经 ChatGPT 登录、OpenRouter、models.dev 目录 provider 或本地服务器（Ollama 等）接入。MIT 许可，Windows 为 beta 且无沙箱。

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

- 单 Rust 二进制，约 3.8 MB，无后台守护进程
- 最多六个并行 agent 以同进程线程运行
- 默认 OS 沙箱运行命令，CI 中剥离模型 key
- 经 ACP 接入 Zed/VS Code，支持 MCP 服务器

## 适用场景

- 在终端让 agent 修复失败测试或完成编码任务
- 在 GitHub Actions/GitLab CI 中自动审查 PR/MR
- 在 Zed 或 VS Code 中通过 ACP 使用编码 agent
- 在本地 Ollama/LM Studio 服务器上运行 agent

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5:  A lightweight, high-performance coding agent for your terminal, editor and CI
> L8:  It runs any model you pick, in your terminal, in Zed or VS Code over ACP, or in CI to review pull and merge request
> L66: llx is a model in a loop over five tools: `bash`, `apply_patch`, `ask`, `agents` and `jobs`. It reads, searches and

## 星数曲线

```mermaid
xychart-beta
    title "localixai/localix-cli 星数(近 8 点)"
    x-axis ["2026-11-25", "2026-12-02", "2026-12-03", "2026-12-10", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 363 --> 440
    line [369, 370, 371, 372, 373, 427, 432, 434]
```

2026-11-25 369 → 2026-12-24 434（+65）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `6c6f0a9a1c20` · [字段定义](../../DATASET.md)*
