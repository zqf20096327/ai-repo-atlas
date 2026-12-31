# localixai/localix-cli

⭐ 474 · Rust · MIT · 推送 2026-12-29 · [GitHub](https://github.com/localixai/localix-cli) · [官网](https://localix.ai/cli) · 组织维护 · 中文 README

**终端/编辑器/CI 通用的轻量编码 agent 单二进制工具**

以 Rust 单二进制（5-7 MB，无常驻后台进程）形式提供的编码 agent，运行在终端、编辑器和 CI 三种场景。核心机制：并行拆分任务给最多 8 个 agent 并各自以测试约束收尾、命令沙箱（无网络、限制写入范围）、长对话外溢到可检索文件、读取图片与 PDF、接入 MCP 服务器与插件。模型接入支持 ChatGPT 登录、OpenRouter、models.dev 列出的各家 key，以及本机 Ollama/LM Studio/llama-server。Windows 为 beta 且无沙箱。MIT 许可，支持 macOS/Linux/Windows。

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

- 单二进制 5-7 MB、无常驻守护进程，可运行任意所选模型
- 最多 8 个 agent 并行处理独立任务并各自通过测试
- 命令沙箱：无网络、限制写入范围，越界需确认
- ACP 协议接入 Zed/VS Code/Neovim/Emacs，提供 llx exec 供 CI 调用

## 适用场景

- 在终端用自然语言修复失败的测试
- 在 CI 中做 PR 评审、issue 分诊、失败运行解释并以 JSON/退出码驱动流水线
- 让编辑器（Zed/VS Code 等）通过 ACP 使用 llx 作为 agent
- 在本地 Ollama/LM Studio 模型上运行编码 agent

## 场景标签

`编码 Agent` `多智能体` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L5:  A lightweight, high-performance coding agent for your terminal, editor and CI
> L40: - **Runs any model.** A ChatGPT sign-in, OpenRouter, your key for a provider from `models.dev`, or Ollama, LM Studi
> L65: `llx exec` runs one task, prints the answer or JSON matching your schema, and ends with an exit code the pipeline c

## 星数曲线

```mermaid
xychart-beta
    title "localixai/localix-cli 星数(近 12 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-10", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 360 --> 484
    line [370, 371, 372, 373, 427, 432, 434, 443, 455, 459, 474, 474]
```

2026-12-02 370 → 2026-12-31 474（+104）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `98a95db4a4d3` · [字段定义](../../DATASET.md)*
