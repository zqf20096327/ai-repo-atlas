# bayusetiawan42/vapecode

⭐ 3 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/bayusetiawan42/vapecode) · [官网](https://github.com/bayusetiawan42/vapecode/releases/latest) · 个人维护

**免账号免 API key 的 Claude Code 式终端编码 Agent，接 OpenCode 免费模型**

单二进制 CLI/TUI 编码代理，采用 Claude Code 的 agent loop、工具与权限架构，通过协议桥把 Anthropic Messages API 翻译到 OpenCode 模型目录。免费模型经内嵌 OpenHop 网关匿名访问，支持 WARP/Tor SOCKS5 出口轮换；也可接 OpenRouter、Ollama 等自有 provider。内置 WebSearch、accept-everything 自动批准模式与网关统计命令。声明为从 source maps 重建的实验版本，部分模块是 stub，与 Anthropic 无关联。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单二进制打包 agent loop、TUI、skills 与工具，无需运行时
- 免费 OpenCode 模型匿名即用，无需账号或 API key
- 协议桥支持 6 种 wire API，可接 OpenRouter/Ollama/LM Studio 等自有 provider
- 内嵌 OpenHop 网关，支持 WARP/Tor SOCKS5 出口轮换

## 适用场景

- 无 Anthropic 账号时在终端使用 Claude Code 式编码代理
- 用自然语言让代理批量执行文件修改与命令
- 本地 Ollama 或 OpenRouter 模型驱动终端编码工作流

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **Unlimited Claude Code** — the Claude Code agent experience, re-plugged onto OpenCode.
> L84: The agent loop, prompts, tools, and permissions are Claude Code's architecture;
> L86: models route through the embedded local OpenHop gateway with optional


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `69a93c53fd7e` · [字段定义](../../DATASET.md)*
