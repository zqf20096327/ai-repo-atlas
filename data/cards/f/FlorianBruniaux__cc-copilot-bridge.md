# FlorianBruniaux/cc-copilot-bridge

⭐ 64 · Shell · MIT · 推送 2026-10-24 · [GitHub](https://github.com/FlorianBruniaux/cc-copilot-bridge) · [官网](https://ccbridge.bruniaux.com/) · 个人维护

**Bash 脚本：为 Claude Code CLI 在多个 AI 后端间切换路由**

以 Bash 脚本（claude-switch）形式为 Claude Code CLI 提供多后端路由：通过三个别名 ccd/ccc/cco 分别走 Anthropic Direct API、GitHub Copilot（经 copilot-api 代理，消耗 premium request 配额）和 Ollama 本地推理，支持会话中切换 40+ 模型。附带健康检查、会话日志、MCP 兼容性 profile 自动生成与模型身份提示注入。Copilot 路径需要订阅与本地运行的 copilot-api；Ollama 路径建议配置 64K 上下文 Modelfile。仓库保留 V1，V2 为 Rust 重写、尚未发布。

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

- 三别名切换 Anthropic Direct / GitHub Copilot / Ollama 本地三种后端
- 支持 40+ 模型与会话中动态切换
- MCP profile 自动排除不兼容 server，并注入模型身份提示
- 健康检查、fail-fast 与会话日志

## 适用场景

- 用已有 GitHub Copilot 订阅驱动 Claude Code CLI 做日常开发
- 处理专有代码时切换到 Ollama 完全离线运行
- 生产场景直连 Anthropic API 付费使用

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L6: > **TL;DR**: Bash script that routes Claude Code CLI through multiple AI providers. Switch between Anthropic Direct 
> L35: A **multi-provider router** for Claude Code CLI that lets you switch between AI backends with simple aliases.
> L41: |**Anthropic Direct**|`ccd`|Production, maximum quality|Pay-per-token|

## 星数曲线

```mermaid
xychart-beta
    title "FlorianBruniaux/cc-copilot-bridge 星数(近 5 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-12-04"]
    y-axis "stars" 60 --> 65
    line [61, 62, 61, 63, 64]
```

2026-11-01 61 → 2026-12-04 64（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `30cb5c3e2e8b` · [字段定义](../../DATASET.md)*
