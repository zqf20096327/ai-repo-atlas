# rokartur/agent

⭐ 26 · Rust · GPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/rokartur/agent) · [官网](https://agent.rokartur.com) · 个人维护

**单二进制 Rust 编码 agent CLI：多账号轮换与改动回退**

以单个 Rust 二进制分发的终端编码 agent：用户用已有的 Claude/ChatGPT/Copilot/Grok 订阅登录，账号达到限额时自动切换到下一个；支持一键回退到之前的提示词并连带恢复文件状态。提供终端 UI、一次性问答与面向脚本/CI 的 headless JSONL 三种运行方式；默认启用跨会话记忆，可读取 Claude Code 的指令与技能文件，支持任意 OpenAI/Anthropic 兼容服务、MCP 服务器与任意语言编写的插件。跨 macOS/Linux/Windows 分发并自带更新命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多账号/多密钥池化，限额时自动切换账号
- 回退改动可同时恢复文件状态（Esc 两次）
- 支持 Ollama、LM Studio 及任意 OpenAI/Anthropic 兼容服务
- 支持 MCP 服务器、插件、skills，并兼容读取 Claude Code 的 CLAUDE.md 与 skills

## 适用场景

- 用已有订阅账号在终端运行编码 agent 修代码、写测试
- 在 CI 中以 headless JSONL 方式运行编码任务
- 在多个订阅账号之间轮换以继续工作
- 接入本地 Ollama/LM Studio 模型进行编码任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: A coding agent in one Rust binary. It signs in with the subscription you already pay for, moves to your next account
> L29: agent                              # terminal UI; /login to pick Claude, ChatGPT, GitHub Copilot or Grok
> L48: - **Any model.** Any OpenAI- or Anthropic-compatible server, Ollama and LM Studio included.

## 星数曲线

```mermaid
xychart-beta
    title "rokartur/agent 星数(近 6 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 10 --> 27
    line [11, 18, 20, 23, 26, 26]
```

2026-12-14 11 → 2026-12-20 26（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `18e6a8572629` · [字段定义](../../DATASET.md)*
