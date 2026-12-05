# mohitsoni48/TurboLLM

⭐ 298 · TypeScript · 推送 2026-12-04 · [GitHub](https://github.com/mohitsoni48/TurboLLM) · [官网](https://turbollm.dev) · 个人维护

**本地 LLM 运行工作台：自动适配 GPU 的推理与编码 agent**

一个本地 AI 工作台：通过 npm 安装或直接 npx 运行，启动本地守护进程并自动为用户 GPU 选择推理引擎，内置流式聊天、作用于本地代码库的编码 agent、自定义 agent（系统提示词 + 工具白名单、SKILL.md 与 MCP）、定时任务。在同一端口提供 Anthropic 与 OpenAI 兼容 API，可将 Claude Code 等编码工具指向本地模型。支持 llama.cpp 等多种引擎与社区 fork，离线运行，无账号无云端 key；需 Node.js 22.13+，GPU 建议但非必需。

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

- 自动检测 GPU 并选择匹配的推理引擎，支持 llama.cpp 兼容引擎与社区 fork
- 同一端口提供 Anthropic 与 OpenAI 兼容 API
- 内置作用于本地代码库的编码 agent 与自定义 agent/技能/MCP 支持
- 离线优先：无账号、无后端，遥测可在设置中关闭

## 适用场景

- 在自己的 GPU 上跑本地模型做聊天与代码工作
- 把 Claude Code 等编码工具指向本地模型使用
- 复用已为 LM Studio 下载的 GGUF 模型文件
- 用定时例程在本地模型上运行每日摘要或夜间测试任务

## 场景标签

`推理引擎` `编码 Agent` `聊天机器人` · 领域:编码与开发

## 证据(README 行号)

> L24: That starts a local daemon, opens the app in your browser, and picks the right inference engine
> L42: TurboLLM speaks the **Anthropic and OpenAI APIs** on the same port, so the tools you already use
> L71: **More than llama.cpp:** llama.cpp, ik_llama.cpp, TurboQuant, KoboldCpp, llamafile, MLX, vLLM,

## 星数曲线

```mermaid
xychart-beta
    title "mohitsoni48/TurboLLM 星数(近 9 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-14", "2026-11-20", "2026-11-21", "2026-11-22", "2026-12-05"]
    y-axis "stars" 284 --> 299
    line [285, 290, 292, 294, 296, 297, 296, 298, 298]
```

2026-11-02 285 → 2026-12-05 298（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `6d222f2d5c65` · [字段定义](../../DATASET.md)*
