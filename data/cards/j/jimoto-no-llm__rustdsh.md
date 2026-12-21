# jimoto-no-llm/rustdsh

⭐ 111 · JavaScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/jimoto-no-llm/rustdsh) · [官网](https://jimoto-no-llm.github.io/rustdsh/) · 组织维护

**运行 AI agent 的 Rust CLI：连接云 API 或本地 Ollama**

rdsh 是面向终端与浏览器的 Rust 编写的 AI agent 启动器：可连接云 API 或下载 Ollama 本地模型，管理 DeepSeek Harness（dsh）的 profiles 与插件，检查会话与共享文件；不装 dsh 时可运行内置 Rust agent。提供 release 安装脚本、cargo install、deb/rpm 包安装，安装器可自动准备缺失的 Node.js/pnpm/DSH 组件。声明为独立社区项目，MIT 许可。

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

- 支持云 API 或 Ollama 本地模型连接，通过 `rdsh setup --web` 配置
- 管理 DeepSeek Harness profiles 与插件（`rdsh plugins install/update`）
- 内置 Rust agent，可在终端（native-tui）或浏览器（native-web）运行
- Protected launch 提供进程隔离与运行时审计校验（仅 Linux x86_64）

## 适用场景

- 在终端或浏览器中与 AI agent 对话工作
- 统一管理 dsh profiles、插件与会话
- 用本地 Ollama 模型替代云 API 进行对话

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: `rdsh` is a Rust CLI for running AI agents in a terminal or browser.
> L6: Use it to connect a cloud API or local Ollama model, manage DeepSeek Harness (`dsh`) profiles and plugins, and inspe

## 星数曲线

```mermaid
xychart-beta
    title "jimoto-no-llm/rustdsh 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-11-26", "2026-12-20", "2026-12-21"]
    y-axis "stars" 107 --> 112
    line [108, 110, 111, 111]
```

2026-11-22 108 → 2026-12-21 111（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `c1735538711c` · [字段定义](../../DATASET.md)*
