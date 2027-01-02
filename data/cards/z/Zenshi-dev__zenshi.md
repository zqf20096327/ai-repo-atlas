# Zenshi-dev/zenshi

⭐ 52 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/Zenshi-dev/zenshi) · [官网](https://github.com/Zenshi-dev) · 个人维护 · 中文 README

**桌面编码 agent：多提供商 API 路由、密钥故障转移与多 agent Swarm**

在本地运行的编码 agent 桌面应用，支持 Windows/macOS/Linux，也可通过 CLI、JSON-RPC 2.0、ACP 或 TypeScript SDK 驱动同一引擎。核心机制：多提供商流式请求翻译（OpenAI Chat/Responses、Anthropic Messages、Gemini）、多 API 密钥池化与 429/5xx 自动故障转移、多种路由策略；支持并行子 agent 与共享消息板的 Swarm、git worktree 隔离、按 diff 预览回滚工作区编辑；通过插件 SDK、MCP 服务器与 16 个内置技能扩展。源码构建需 Node.js 22+ 与 pnpm 9+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 API 密钥池化，429/5xx 自动故障转移与 6 种路由策略
- 并行子 agent 与 Swarm 共享消息板、拓扑图、git worktree 隔离
- 基于 Rust 的 OS 写入沙箱与文件回滚（diff 预览）
- 插件 SDK、MCP 接入、16 个内置技能与 6 种 CLI 运行模式

## 适用场景

- 在本地对多个提供商的 API key 做池化与故障转移路由
- 并行运行多个子 agent 协作完成编码任务
- 对 agent 的工作区修改做 diff 预览与回滚

## 场景标签

`编码 Agent` `多智能体` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Run a coding agent on your own machine across OpenAI, Anthropic, Gemini, DeepSeek, OpenRouter, and Ollama.
> L40: |Multi-provider router|Translates streaming requests across OpenAI Chat, OpenAI Responses, Anthropic Messages, and 
> L50: - **Desktop app**: Native installers for Windows, macOS, and Linux, with system-proxy-aware streaming auto-updates.

## 星数曲线

```mermaid
xychart-beta
    title "Zenshi-dev/zenshi 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 51 --> 53
    line [52, 52]
```

2027-01-01 52 → 2027-01-02 52（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `c25759d24ade` · [字段定义](../../DATASET.md)*
