# mohitsoni48/TurboLLM

⭐ 300 · TypeScript · 推送 2026-12-06 · [GitHub](https://github.com/mohitsoni48/TurboLLM) · [官网](https://turbollm.dev) · 个人维护

**本地 LLM 推理工作区：在自有 GPU 上运行模型并接入编码 Agent**

通过 npx/npm 分发的本地工具：启动守护进程后自动检测 GPU 并选择匹配的推理引擎，支持 llama.cpp 系引擎与社区 fork，按硬件自动调优启动参数并显示实测 tokens/sec。在同一端口提供 Anthropic 与 OpenAI 兼容 API，可把 Claude Code 等 CLI 指向本地模型。功能含流式聊天、仓库内编码 Agent、自定义 Agent/SKILL.md/MCP、定时任务。需 Node.js 22.13+；GPU 建议非必需；仅做推理，不支持训练/微调。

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

- 同一端口提供 Anthropic 与 OpenAI 兼容 API，可运行 Claude Code/opencode 等 CLI
- 自动检测 GPU、按硬件调优启动参数并展示实测 tokens/sec
- 支持 llama.cpp、ik_llama.cpp、KoboldCpp、MLX、vLLM、SGLang 等引擎及社区 fork
- 自定义 Agent、SKILL.md 技能、MCP 服务器与定时例程

## 适用场景

- 在自有 GPU 上运行本地模型驱动编码 Agent
- 把已有的 Claude Code 等 CLI 工具切换到本地模型
- 复用已下载的 GGUF 模型文件而无需重新下载
- 通过局域网向手机/笔记本提供本地模型服务

## 场景标签

`推理引擎` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L24: That starts a local daemon, opens the app in your browser, and picks the right inference engine
> L42: TurboLLM speaks the **Anthropic and OpenAI APIs** on the same port, so the tools you already use
> L56: on your hardware, runs **any** `llama.cpp`-compatible engine (including community forks), and

## 星数曲线

```mermaid
xychart-beta
    title "mohitsoni48/TurboLLM 星数(近 9 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-14", "2026-11-20", "2026-11-21", "2026-11-22", "2026-12-07"]
    y-axis "stars" 284 --> 301
    line [285, 290, 292, 294, 296, 297, 296, 298, 300]
```

2026-11-07 285 → 2026-12-07 300（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `df94d94cc363` · [字段定义](../../DATASET.md)*
