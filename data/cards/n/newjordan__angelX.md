# newjordan/angelX

⭐ 57 · Rust · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/newjordan/angelX) · [官网](https://angelx.dev) · 个人维护

**给开发者的 Rust 终端 agent 运行框架，接入本地与 API 模型**

Rust 编写的终端工具，定位为编码与研究 agent 的 harness/cockpit：通过 /setup 自动探测本地推理服务，用 /model、/think 在会话中切换模型；原生 Rust 线路层支持 OpenAI Responses API、Chat Completions 与 Anthropic Messages API。提供主题化 GPU 终端界面、跨会话记忆（Atlas）、Cartridge 扩展机制与 /loop 自主循环及每轮回执输出。安装脚本覆盖 Linux x86_64/arm64 与 Apple silicon；核心约 43–69 MB，可选加装 Delve 模块。面向在仓库中运行 agent 的开发与研究人员。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- /setup 自动探测 vLLM、llama.cpp、Ollama、LM Studio、SGLang 本地服务
- 原生支持 OpenAI Responses API、Chat Completions 与 Anthropic Messages API
- 支持 /loop 自主循环、/goal 验收检查与每轮回执输出
- 附带 glass GPU 终端与可插拔 Cartridge 扩展机制

## 适用场景

- 在终端里用本地模型对代码库执行编码任务
- 接入多家 API 提供方或本地服务器运行研究 agent
- 在同一会话中组合本地与云端模型（/moa formations）

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L6:  The open-source Rust terminal cockpit for coding and research agents — built to unlock local models and outperform 
> L37: - **Local models first:** `/setup` auto-detects **`vLLM`**, **`llama.cpp`**, **`Ollama`**, **`LM Studio`**, and **`
> L118: - **Native Rust wire layer:** Speaks **OpenAI Responses API** (persistent WebSocket `responses_websockets` with Pi

## 星数曲线

```mermaid
xychart-beta
    title "newjordan/angelX 星数(近 10 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-27", "2026-12-31"]
    y-axis "stars" 44 --> 59
    line [45, 46, 48, 50, 55, 56, 58, 56, 57, 57]
```

2026-12-14 45 → 2026-12-31 57（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `5a056b44245e` · [字段定义](../../DATASET.md)*
