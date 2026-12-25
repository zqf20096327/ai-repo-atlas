# sky-valley/pi

⭐ 104 · Go · MIT · 推送 2026-12-24 · [GitHub](https://github.com/sky-valley/pi) · 个人维护

**pi 的纯 Go 移植：多 provider LLM API、agent 循环与编码 agent CLI**

将 Mario Zechner 的 pi（pi-ai 统一多 provider LLM API、pi-agent-core agent 循环、pi-coding-agent CLI）移植为纯 Go，无需 Node.js 运行时，面向希望在 Go 技术栈中原生运行 pi 的团队。包含统一流式协议、带工具调用的 agent 运行时、八个内置编码工具、JSONL 会话持久化、SDK 门面（coding.NewSession）、SSH 远程执行环境模块，以及用于与上游逐字节对比的 difftest 差分验证。未移植上游的交互式 TUI、扩展运行时及部分依赖第三方协议的 provider。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一多 provider LLM API，覆盖 999 模型目录（Anthropic Messages、OpenAI Chat Completions/Responses、Google Gemini 的 SSE 实现）
- agent 运行时：AgentLoop、工具调用、steering/follow-up 队列、串行+并行工具执行、hooks
- 编码 agent：read/write/edit/bash/powershell/ls/find/grep 八个内置工具，AGENTS.md/CLAUDE.md 上下文与 Agent Skills 支持
- SDK 门面 coding.NewSession：自定义工具、流式订阅、会话持久化/恢复与上下文压缩

## 适用场景

- Go 技术栈团队在不引入 Node.js 的情况下嵌入 pi 的编码 agent
- 为应用构建跨 Anthropic/OpenAI/Google 的统一 LLM 调用层
- 通过 SSH 远程执行环境在远程主机上运行 agent 文件/命令操作

## 场景标签

`编码 Agent` `Agent 框架` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L4: > unified multi-provider LLM API, the `pi-agent-core` agent loop, and the `pi-coding-agent` CLI —
> L8: harness and self-extensible coding agent — built so heavy Go shops can run pi natively
> L22: |`agent`|`@earendil-works/pi-agent-core`|The agent runtime: low-level `AgentLoop`, the stateful `Agent` with tool c

## 星数曲线

```mermaid
xychart-beta
    title "sky-valley/pi 星数(近 14 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-05", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 91 --> 105
    line [92, 94, 93, 94, 96, 97, 98, 99, 100, 101, 102, 103, 104, 104]
```

2026-11-26 92 → 2026-12-25 104（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `46412c4b35a5` · [字段定义](../../DATASET.md)*
