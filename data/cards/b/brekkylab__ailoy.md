# brekkylab/ailoy

⭐ 307 · Rust · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/brekkylab/ailoy) · [官网](https://ailoy.co) · 组织维护

**给每个 Agent 配独立 microVM 沙箱的多语言 SDK**

Ailoy 是在自有代码中构建 AI agent 的开源 SDK：SDK 在宿主机上运行 agent 工具循环，配套的 virtx 基于 krun 为每个 agent 提供独立 Linux microVM 沙箱，agent 可在其中安装软件、运行代码、读写文件、使用 GPU 运行 ML 模型。支持 Python、JavaScript/TypeScript、Rust 三种 API，运行于 Linux、Windows、macOS。无系统级依赖，但模型需通过提供商 CLI（Claude Code/Codex/Gemini CLI）或带 API key 的后端运行。Windows 沙箱依赖 Windows Hypervisor Platform 可选功能。README 标注 API 可能在版本间变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每个 agent 获得独立 Linux microVM 沙箱，可安装软件、运行代码、管理文件
- VM 支持 GPU，agent 可在沙箱内运行 ML 模型
- 提供 Python、JavaScript/TypeScript、Rust 三种语言 API
- 模型后端可切换：提供商 CLI、API key、Bedrock/OpenRouter/vLLM/Ollama 等

## 适用场景

- 构建需要在沙箱中执行代码和安装软件的 agent
- 让 agent 在 VM 内使用 GPU 运行图像分割、TTS 等模型
- 用 Python/Node/Rust 在自有代码中集成 agent 工具循环

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L14: Ailoy is an open-source SDK for building AI agents right in your own code. Every agent gets a Linux VM of its own a
> L135: Agent stacks are often put together from separate pieces: a library that runs the loop around the model, a hosted 
> L137: - The **Ailoy SDK** runs the agent loop on your host. It sends the prompt to the model, runs the tool calls the mo

## 星数曲线

```mermaid
xychart-beta
    title "brekkylab/ailoy 星数(近 19 点)"
    x-axis ["2026-11-16", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15"]
    y-axis "stars" 144 --> 321
    line [158, 159, 188, 201, 204, 208, 211, 212, 222, 238, 242, 244, 261, 288, 304, 305, 306, 307, 307]
```

2026-11-16 158 → 2026-12-15 307（+149）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `b305ffc892c3` · [字段定义](../../DATASET.md)*
