# rokartur/agent

⭐ 27 · Rust · GPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/rokartur/agent) · [官网](https://agent.rokartur.com) · 个人维护

**单二进制 Rust 编码 agent：多账号轮换与可回滚的代码助手**

以单个 Rust 二进制分发的命令行编码 agent，通过用户已有的 Claude/ChatGPT/Copilot/Grok 订阅登录，账号达到限额后自动切换下一账号；提供终端 UI、一次性输出与 JSONL headless 三种运行方式。关键机制包括跨会话持久记忆（MEMORY.md 索引）、Esc 两次回滚提示词与文件、按行锚点的失效拒绝编辑、语言服务器自检、并行子代理与 git worktree 会话，兼容 Claude Code 的指令文件与技能目录。安装脚本会检查 Git、Bash 等工具，缺失时会尝试补装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多账号与多密钥限额后自动切换，支持 usagefleet 池化堆叠限额
- Rewind：回到早前提示词时文件一并回退
- 兼容读取 CLAUDE.md/AGENTS.md、.claude/skills 与 MCP 服务器
- 支持任意 OpenAI/Anthropic 兼容服务器及 Ollama、LM Studio

## 适用场景

- 在终端里让 AI 直接修 bug、写解释器、修 lint
- 多个订阅账号轮换使用以应对单账号限额
- 在 CI 中以 --headless JSONL 方式运行编码任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: A coding agent in one Rust binary. It signs in with the subscription you already pay for, moves to your next account
> L48: - **Any model.** Any OpenAI- or Anthropic-compatible server, Ollama and LM Studio included.
> L55: - **Extensible.** Plugins in any language, MCP servers, skills, prompts and saved workflows, all in `~/.agents`.

## 星数曲线

```mermaid
xychart-beta
    title "rokartur/agent 星数(近 7 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23"]
    y-axis "stars" 10 --> 28
    line [11, 18, 20, 23, 26, 27, 27]
```

2026-12-14 11 → 2026-12-23 27（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `779b9eb4b0a3` · [字段定义](../../DATASET.md)*
