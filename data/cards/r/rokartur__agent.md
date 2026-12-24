# rokartur/agent

⭐ 28 · Rust · GPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/rokartur/agent) · [官网](https://agent.rokartur.com) · 个人维护

**单二进制 Rust 编码 agent：多账号轮换与变更回退**

以单个 Rust 二进制分发的编码 agent CLI，提供终端 TUI、一次性执行与 headless JSONL 三种运行方式。登录用户已订阅的 Claude/ChatGPT/Copilot/Grok 账号，账号达限后自动切换下一账号；支持 API key 与 OpenRouter。核心机制包括文件级变更回退、行锚点编辑防过期、编辑后语言服务器自检、跨会话持久记忆（MEMORY.md），并兼容读取 Claude Code 的指令与技能文件。安装脚本会检查 Git/Bash/ripgrep 等工具。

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

- 单 Rust 二进制，支持 TUI、one-shot 与 headless JSONL 运行
- 多账号/多 key 池化，达限自动切换，含 usagefleet 聚合
- Esc 两次回退到 earlier prompt 且文件状态一并回退
- 持久记忆与 Claude Code 的 CLAUDE.md/skills 文件兼容

## 适用场景

- 用已有订阅账号在终端驱动模型修改代码
- 在 CI 脚本中以 headless JSONL 方式运行编码任务
- 多设备间通过远端会话接续编码任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: A coding agent in one Rust binary. It signs in with the subscription you already pay for, moves to your next account
> L29: agent                              # terminal UI; /login to pick Claude, ChatGPT, GitHub Copilot or Grok
> L48: - **Any model.** Any OpenAI- or Anthropic-compatible server, Ollama and LM Studio included.

## 星数曲线

```mermaid
xychart-beta
    title "rokartur/agent 星数(近 7 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-24"]
    y-axis "stars" 10 --> 28
    line [11, 18, 20, 23, 26, 27, 27]
```

2026-12-14 11 → 2026-12-24 27（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `b4e1a614b299` · [字段定义](../../DATASET.md)*
