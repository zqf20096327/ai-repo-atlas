# AntigmaLabs/ante

⭐ 2,106 · Rust · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/AntigmaLabs/ante) · [官网](https://ante.run) · 组织维护

**离线优先的 Rust 终端编码 agent harness**

Ante 是一个约 15 MB 的自包含 Rust 二进制编码 agent harness，无运行时依赖。用户可在终端 TUI、无头 CI、编辑器（ACP）、Slack/Discord 网关或以 SDK 方式运行它，通过自带 API key 接入 Anthropic、OpenAI、Gemini、DeepSeek 等云端模型，或用内置推理引擎加载本地 GGUF 模型完全离线运行（上下文可低至 32K）。行为通过 settings 文件与 --profile 配置系统提示、工具集与权限；提供 JSONL 无头模式、会话恢复与 /term 终端编排。Windows 需 WSL。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置本地推理引擎，无需 API key 即可离线运行 agent 循环
- 单二进制设计：Grep、git 等原语内嵌，支持 JSONL 无头模式与会话恢复
- settings profile 可替换系统提示、工具集、skills 与权限，同一二进制切换多种 agent 形态
- 通过 /term 编排 Claude Code、Codex 等其他 agent 的交互会话

## 适用场景

- 在终端中对代码库进行问答、修改与测试
- 在 CI 管道或脚本中以 JSONL 无头模式调用 agent
- 用本地模型处理敏感文件而不上传到远程 API
- 在 Zed/JetBrains 编辑器或 Slack/Discord 中驱动 agent

## 场景标签

`编码 Agent` `推理引擎` · 领域:编码与开发

## 证据(README 行号)

> L5: **A ghost in your shell.** One ~15 MB Rust binary from Antigma Labs with zero runtime dependencies, built to get the
> L7: Bring your own API keys (Anthropic, OpenAI, Gemini, DeepSeek, Grok, OpenRouter, or custom endpoints) or run locally 
> L16: ante --offline-model qwen3.8-27b -p "add error handling"        # zero API keys, runs locally

## 星数曲线

```mermaid
xychart-beta
    title "AntigmaLabs/ante 星数(近 10 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 2046 --> 2111
    line [2051, 2052, 2053, 2055, 2057, 2058, 2059, 2068, 2106, 2106]
```

2026-11-26 2,051 → 2026-12-08 2,106（+55）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `64b9c03af1f9` · [字段定义](../../DATASET.md)*
