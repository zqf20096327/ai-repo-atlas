# brekkylab/ailoy

⭐ 339 · Rust · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/brekkylab/ailoy) · [官网](https://ailoy.co) · 组织维护

**三语言内置 microVM 沙箱的开源 agent SDK**

Ailoy 是面向 Python、Node.js 与 Rust 的开源模型无关 agent SDK：SDK 在宿主机运行 agent 循环，配套 virtx 为每个 agent 提供独立 Linux microVM（基于 krun，无需 Docker），agent 可在其中安装软件、写代码、经 Vulkan 使用宿主 GPU 并持久化文件。模型接入默认走 Claude Code、Codex、Gemini CLI 登录，或经 API key 调用；0.3 版与 0.2 不兼容，API 仍处变动期，沙箱内不支持 CUDA，宿托管自动扩缩场景需另行选择。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个 agent 获得独立 Linux microVM 沙箱，无需 Docker 与守护进程
- Python/Node.js/Rust 三语言共用同一套 builder 与运行循环，源自同一 Rust 核心
- 支持 Claude、GPT、Gemini 经 CLI 登录运行，无需 API key；也支持 API key 与 OpenRouter、Bedrock、自建服务后端
- VM 经 Vulkan 使用宿主 GPU，agent 可在沙箱内运行 ML 模型

## 适用场景

- 为 agent 提供隔离沙箱来安装软件和执行自写代码
- 在已有 Claude 或 ChatGPT 订阅下无需 API key 运行 agent
- 让 agent 在沙箱 GPU 上分割视频或运行语音模型
- 用统一 API 在三种语言中构建工具调用 agent

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L17: Ailoy is an open-source, model-agnostic agent SDK for Python, Node.js and Rust, with the sandbox built in. Every ag
> L34: - **A model-agnostic alternative to the Claude Agent SDK and the OpenAI Agents SDK.** The agent loop, shell and fil
> L163: - The **Ailoy SDK** runs the agent loop on your host. It sends the prompt to the model, runs the tool calls the mo

## 星数曲线

```mermaid
xychart-beta
    title "brekkylab/ailoy 星数(近 23 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23"]
    y-axis "stars" 141 --> 359
    line [159, 188, 201, 204, 208, 211, 212, 222, 238, 242, 244, 261, 288, 304, 305, 306, 307, 308, 324, 335, 337, 341, 339]
```

2026-11-24 159 → 2026-12-23 339（+180）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `0582ea90a66b` · [字段定义](../../DATASET.md)*
