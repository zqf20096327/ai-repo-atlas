# mohitsoni48/TurboLLM

⭐ 301 · TypeScript · 推送 2026-12-17 · [GitHub](https://github.com/mohitsoni48/TurboLLM) · [官网](https://turbollm.dev) · 个人维护

**本地 LLM 工作区：按 GPU 自动调优运行任意引擎并提供 API**

以 npm 包与桌面应用分发的本地 LLM 工作区，含流式聊天、编码 agent、自定义 agent/skill/MCP 与定时例程。启动 daemon 后按 GPU 自动选择并调优推理引擎（llama.cpp 兼容，含社区 fork），提供 OpenAI/Anthropic 兼容 API，可将 Claude Code 等编码工具指向本地模型。离线运行、无需账号；需 Node.js 22.13+，GPU 推荐但非必需；仅做推理，不支持训练/微调；默认开启匿名遥测，可用 --no-telemetry 关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动检测 GPU 并调优引擎启动参数，模型列表显示实测 tokens/sec
- 同端口提供 Anthropic 与 OpenAI 兼容 API，turbollm launch 直接运行 Claude Code 等 CLI
- 支持 llama.cpp、ik_llama.cpp、KoboldCpp、MLX、vLLM、SGLang 等多引擎与社区 fork
- 内置聊天、编码 agent、自定义 agent/skill/MCP 与定时例程

## 适用场景

- 在本地 GPU 上搭建 Claude/Codex 风格的工作区
- 让编码 agent 工具指向本地模型而非云端
- 复用已为 LM Studio 下载的 GGUF 模型文件
- 通过 --addr 在局域网内从手机/笔记本访问本地模型

## 场景标签

`推理引擎` `编码 Agent` `聊天机器人` · 领域:编码与开发

## 证据(README 行号)

> L24: That starts a local daemon, opens the app in your browser, and picks the right inference engine
> L42: TurboLLM speaks the **Anthropic and OpenAI APIs** on the same port, so the tools you already use
> L71: **More than llama.cpp:** llama.cpp, ik_llama.cpp, TurboQuant, KoboldCpp, llamafile, MLX, vLLM,

## 星数曲线

```mermaid
xychart-beta
    title "mohitsoni48/TurboLLM 星数(近 7 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-12-07", "2026-12-17", "2026-12-18"]
    y-axis "stars" 295 --> 302
    line [296, 297, 296, 298, 300, 301, 301]
```

2026-11-19 296 → 2026-12-18 301（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `2ea8d945a7c3` · [字段定义](../../DATASET.md)*
