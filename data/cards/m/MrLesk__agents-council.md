# MrLesk/agents-council

⭐ 78 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/MrLesk/agents-council) · [官网](https://agents-council.com) · 个人维护

**让多个终端 AI 编码 Agent 在群聊中协作讨论的工具**

通过伪终端（PTY）驱动 Claude Code、Codex、Antigravity、Pi 等交互式 CLI Agent，使其在同一群聊线程中共同回答问题；支持独立回答或一轮互相批评的讨论模式，浏览器工作区可实时查看嵌入终端、处理权限请求与引用输出。无需 API key 或 SDK，复用用户已有的登录订阅。提供 council ask（一次性问答）与 council talk（多轮会话）命令，--json 模式可被其他 Agent 程序化调用；终端适配器 15 行代码即可接入新 Agent。需 Bun 1.4.5+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 PTY 驱动真实交互式 CLI，无需 API key 与 SDK
- 群聊讨论模式：agent 可见彼此回复并运行一轮限定批评
- 15 行终端适配器接入任意 CLI Agent，可编译为单二进制
- --json 结构化输出支持 agent-to-agent 程序化调用

## 适用场景

- 让多个编码 Agent 从不同角度评审同一段代码改动
- 以 --json 模式让自己的 Agent 咨询一组专家 Agent
- 在浏览器中同时观察多个 Agent CLI 的实时终端与工具调用

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Run Claude Code, Codex, Antigravity, Pi, or any terminal agent together in one group chat or from your shell.
> L20: - **Real interactive CLIs, not API wrappers:** Every agent runs locally inside its own pseudo-terminal (`@xterm/hea

## 星数曲线

```mermaid
xychart-beta
    title "MrLesk/agents-council 星数(近 7 点)"
    x-axis ["2026-11-24", "2026-11-28", "2026-12-07", "2026-12-09", "2026-12-16", "2026-12-21", "2026-12-23"]
    y-axis "stars" 74 --> 79
    line [75, 76, 77, 78, 77, 78, 78]
```

2026-11-24 75 → 2026-12-23 78（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `5a520c25f92a` · [字段定义](../../DATASET.md)*
