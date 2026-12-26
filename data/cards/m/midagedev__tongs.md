# midagedev/tongs

⭐ 7 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/midagedev/tongs) · 个人维护

**Rust 编写的终端编码 agent 框架：对接本地模型服务器**

以单二进制形式提供的终端 agent 工具，含交互式 chat 与无头 runner，让模型在指定文件夹内读写文件、运行命令、调用 MCP 工具。面向自建模型服务器的用户（llama-server、bloomery-serve、Strata 等），兼容任意 OpenAI 协议端点。机制包括：默认写操作先展示 diff 询问、OS 沙箱限制写入范围、八个时点的 hooks、SKILL.md 技能、append-only 会话日志以复用服务器前缀缓存、tongs doctor 检查服务器用量与缓存复用。尚无 Windows 构建，1.0 前格式可能变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单二进制（7.8–9.8 MB），自带沙箱与默认询问的权限模式
- 会话为 append-only 日志，支持服务器前缀缓存复用
- tongs doctor 可检查服务器用量、缓存与工具调用
- hooks（8 个时点）与 Agent Skills（SKILL.md）扩展机制

## 适用场景

- 用本地 llama-server/Ollama 等跑终端编码 agent
- 无头模式批量执行任务并用 JSON Schema 校验结果
- 会话前检测模型服务器的缓存复用与工具调用是否正常

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: tongs is a small agent harness for the terminal, written in Rust: a chat and a headless runner that let a model read
> L7: server (`llama-server`, `bloomery-serve`, Strata), and it works with any OpenAI-compatible endpoint, local or hosted
> L67: - Four modes, `ask` (the default), `edits`, `plan` and `all` (Shift-Tab cycles the first three), and allow and deny

## 星数曲线

```mermaid
xychart-beta
    title "midagedev/tongs 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 6 --> 8
    line [7, 7]
```

2026-12-25 7 → 2026-12-26 7（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `7159f899c0cc` · [字段定义](../../DATASET.md)*
