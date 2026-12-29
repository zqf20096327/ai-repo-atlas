# rokartur/agent

⭐ 30 · Rust · GPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/rokartur/agent) · [官网](https://agent.rokartur.com) · 个人维护

**单二进制 Rust 编码 agent CLI：复用已购订阅并支持回滚**

以单个 Rust 二进制分发的终端编码 agent，通过用户已有的 Claude/ChatGPT 等订阅登录，在账号达到限额时切换到下一个账号。提供终端 UI、一次性问答（-p）与 JSONL headless 三种运行方式；编辑文件时可回退到先前提示词（含文件状态），按行锚点的过期编辑会被拒绝。默认开启跨会话持久记忆，兼容读取 Claude Code 的 CLAUDE.md、skills 与 hooks 文件，支持 MCP 服务器、任意语言插件、子代理与跨机器会话。GPL-3.0-or-later 许可。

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

- 多账号/多密钥轮换：一个账号达限额后自动切换下一个
- Rewind：回到更早提示词并同步回退文件状态
- 兼容 Claude Code 的指令文件、skills、hooks 与 MCP 服务器导入
- 多种登录途径：订阅登录、API key、OpenRouter、Ollama 与 LM Studio

## 适用场景

- 在终端里让 agent 修复 lint、分析不稳定测试并直接改代码
- 在 CI 脚本中以 JSONL headless 模式运行编码任务
- 在多个订阅账号之间自动轮换以继续长时间会话
- 在已有 Claude Code 配置的项目中沿用原有指令与技能

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: A coding agent in one Rust binary. It signs in with the subscription you already pay for, moves to your next account
> L29: agent                              # terminal UI; /login to pick Claude, ChatGPT, GitHub Copilot or Grok

## 星数曲线

```mermaid
xychart-beta
    title "rokartur/agent 星数(近 10 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 10 --> 31
    line [11, 18, 20, 23, 26, 27, 28, 29, 30, 30]
```

2026-12-14 11 → 2026-12-29 30（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `13ff746e52d5` · [字段定义](../../DATASET.md)*
