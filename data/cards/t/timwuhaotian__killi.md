# timwuhaotian/killi

⭐ 56 · Rust · MIT · 推送 2026-12-03 · [GitHub](https://github.com/timwuhaotian/killi) · [官网](https://timwuhaotian.github.io/killi/) · 个人维护 · 中文 README

**终端 AI 编码 agent：轻量单二进制，提示缓存友好**

用 Rust 编写的终端 AI 编码 agent，发布为约 7 MB 的单一原生二进制，无需运行时，支持 macOS（arm64）与 Linux。读取代码、运行命令、编辑文件，通过固定系统提示与仅追加历史实现 70–90% 的提示缓存命中，以降低 token 消耗。支持 MCP 服务器、子 agent、plan 模式、skills、hooks、AGENTS.md、会话记忆与后台任务。限制：无 Windows/Intel Mac 支持、无审批提示、会话中不能增删工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 单一 ~7 MB 原生二进制，启动 <10 ms，运行一个提示约 18 MB 内存
- 提示缓存命中率 70–90%（固定系统提示 + 仅追加历史）
- 支持 MCP、subagents/swarms（最多 128）、plan mode、skills、hooks、AGENTS.md
- 兼容 OpenAI/Anthropic/OpenAI Responses 协议及 ChatGPT 订阅登录

## 适用场景

- 在终端中让 AI agent 读取代码、修改文件并运行命令
- 长时间编码会话中控制 token 与缓存成本
- 并行运行多个子 agent/swarm 处理批量任务
- 用 /undo 与 git 作为无审批工作流的安全网

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: **killi is a fast, tiny, free and open-source AI coding agent for your terminal**, written in
> L13: Anthropic-compatible or OpenAI Responses LLM, including ChatGPT subscriptions. It supports MCP
> L64: ## Install

## 星数曲线

```mermaid
xychart-beta
    title "timwuhaotian/killi 星数(近 10 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-15", "2026-11-19", "2026-12-02", "2026-12-05"]
    y-axis "stars" 15 --> 59
    line [18, 24, 45, 52, 53, 55, 56, 55, 56, 56]
```

2026-11-01 18 → 2026-12-05 56（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `ac7ba124b22c` · [字段定义](../../DATASET.md)*
