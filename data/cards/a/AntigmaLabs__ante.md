# AntigmaLabs/ante

⭐ 2,697 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/AntigmaLabs/ante) · [官网](https://ante.run) · 组织维护

**零依赖 Rust 编码 agent 运行时：云端或离线驱动多种模型**

单文件约 15 MB Rust 二进制的 agent harness，无运行时依赖。支持自带 API key（Anthropic、OpenAI、Gemini、DeepSeek、Grok、OpenRouter、自定义端点）或内置本地推理引擎加载 GGUF 模型，上下文最小 32K。提供交互 TUI、headless JSONL、stdio 服务器、Zed/JetBrains ACP、Slack/Discord Gateway 等运行模式；通过 profile/settings 文件替换系统提示词、工具集与权限；支持 /term 编排其他 agent CLI 会话。macOS/Linux 经脚本安装，Windows 走 WSL。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制零运行时依赖，内置本地 GGUF 推理引擎与自适应上下文
- profile 机制可整体替换系统提示词、工具集、权限规则
- /term 终端编排其他 agent 会话，可作为持久子代理
- JSONL headless/daemon、ACP、Gateway、SDK 与 llms.txt 供程序化调用

## 适用场景

- 无外网或不想暴露 API key 的本地编码任务
- CI 脚本中调用结构化 JSONL 输出的 agent 任务
- 把敏感文件脱敏工作留在本地模型处理
- 同时协调 Claude Code/Codex 等多个 agent 会话

## 场景标签

`编码 Agent` `推理引擎` · 领域:编码与开发

## 证据(README 行号)

> L7: Bring your own API keys (Anthropic, OpenAI, Gemini, DeepSeek, Grok, OpenRouter, or custom endpoints) or run locally 
> L48: - **Self-contained.** Ante installs and runs a hardware-matched inference engine itself, finds models on disk, esti
> L172: For project-specific workflows, Ante loads `.ante/settings.json` from the nearest ancestor directory, layering too

## 星数曲线

```mermaid
xychart-beta
    title "AntigmaLabs/ante 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 1993 --> 2761
    line [2057, 2058, 2059, 2068, 2106, 2119, 2176, 2191, 2223, 2250, 2269, 2247, 2262, 2302, 2344, 2377, 2414, 2446, 2467, 2489, 2513, 2539, 2563, 2589, 2648, 2677, 2697]
```

2026-12-03 2,057 → 2027-01-01 2,697（+640）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `f15e3e0c4a6d` · [字段定义](../../DATASET.md)*
