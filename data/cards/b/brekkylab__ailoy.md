# brekkylab/ailoy

⭐ 345 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/brekkylab/ailoy) · [官网](https://ailoy.co) · 组织维护

**给开发者的开源 agent SDK，内置每 agent 专属 microVM 沙箱**

Ailoy 是面向 Python、Node.js 和 Rust 的开源、模型无关 agent SDK，把 agent 循环与沙箱合并在一个库中：每个 agent 获得由 virtx（基于 krun）运行的独立 Linux microVM，可在其中安装软件、写代码、使用 GPU 与保存文件，无需 Docker 或守护进程。默认通过 Claude Code、Codex、Gemini CLI 登录态调用模型，也可用 API key 或 Bedrock/OpenRouter/自建后端。支持 agent loop、shell 与文件工具、MCP、skills 与记忆；GPU 通过 Vulkan 暴露（沙箱内不支持 CUDA）。0.3 起 API 与 0.2 不兼容。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 每个 agent 独享 Linux microVM 沙箱，基于 virtx/krun，无需 Docker
- Python/Node.js/Rust 三语言同一 API，源自一个 Rust 核心
- 默认用 Claude/Codex/Gemini CLI 登录态运行，自有套餐无需 API key
- 支持 MCP、skills、记忆，沙箱 GPU 走 Vulkan

## 适用场景

- 让 agent 在隔离 VM 里安装软件并自主写代码执行
- 在自有 Claude/ChatGPT/Gemini 订阅上跑 agent 而不买 API key
- 在沙箱 GPU 上运行 SAM3、TTS 等 ML 模型的 agent 示例
- 构建需要文件持久化与通用计算环境的 agent

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L17: Ailoy is an open-source, model-agnostic agent SDK for Python, Node.js and Rust, with the sandbox built in. Every ag
> L34: - **A model-agnostic alternative to the Claude Agent SDK and the OpenAI Agents SDK.** The agent loop, shell and fil
> L163: - The **Ailoy SDK** runs the agent loop on your host. It sends the prompt to the model, runs the tool calls the mo

## 星数曲线

```mermaid
xychart-beta
    title "brekkylab/ailoy 星数(近 21 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 228 --> 355
    line [238, 242, 244, 261, 288, 304, 305, 306, 307, 308, 324, 335, 337, 341, 339, 341, 340, 342, 343, 345, 345]
```

2026-12-03 238 → 2027-01-01 345（+107）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `e20386f80a3c` · [字段定义](../../DATASET.md)*
