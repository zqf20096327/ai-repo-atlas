# mohitsoni48/TurboLLM

⭐ 309 · TypeScript · 推送 2026-12-29 · [GitHub](https://github.com/mohitsoni48/TurboLLM) · [官网](https://turbollm.dev) · 个人维护

**在本地 PC 运行 LLM 的全功能工作区：聊天、编码 agent、兼容 API**

开源的本地 LLM 工作区，提供流式聊天、在真实仓库中读改代码并运行命令的编码 agent、自定义 agent（系统提示+工具白名单）、SKILL.md 技能、MCP 服务器与定时任务。同一端口提供 Anthropic/OpenAI 兼容 API，可让 Claude Code 等现有工具指向本地模型。根据 GPU 自动选择并调优推理引擎（llama.cpp 及其分支、MLX、vLLM 等），显示实测 tokens/sec。需 Node.js 22.13+，GPU 推荐但不必需，仅推理不支持训练。默认开启匿名遥测，可关闭。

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

- 同一端口提供 Anthropic 与 OpenAI 兼容 API
- 按 GPU 自动选择引擎并基准调优启动参数，显示实测 t/s
- 支持任意 llama.cpp 兼容引擎与社区分支，复用已下载的模型
- 内置编码 agent、自定义 agent、SKILL.md 技能与定时 Routines

## 适用场景

- 在本地 GPU 上跑自己的模型做聊天和编码助手
- 让 Claude Code 等工具指向本地模型而不用云端 key
- 通过局域网让手机和笔记本共用同一本地模型
- 用定时任务在本地模型上跑每日摘要或夜间测试

## 场景标签

`编码 Agent` `推理引擎` `模型量化` · 领域:编码与开发

## 证据(README 行号)

> L5:  The open-source Claude/Codex-style AI workspace — chat, a coding agent, custom agents and
> L28: That starts a local daemon, opens the app in your browser, and picks the right inference engine
> L46: TurboLLM speaks the **Anthropic and OpenAI APIs** on the same port, so the tools you already use

## 星数曲线

```mermaid
xychart-beta
    title "mohitsoni48/TurboLLM 星数(近 11 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-17", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 297 --> 311
    line [298, 300, 301, 304, 305, 306, 307, 309, 310, 309, 309]
```

2026-12-04 298 → 2027-01-02 309（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `5de086dd5e4a` · [字段定义](../../DATASET.md)*
