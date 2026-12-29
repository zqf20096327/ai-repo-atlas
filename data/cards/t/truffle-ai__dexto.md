# truffle-ai/dexto

⭐ 662 · TypeScript · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/truffle-ai/dexto) · [官网](https://dexto.ai) · 组织维护

**为开发者构建 AI Agent 提供编排层与 SDK/CLI 工具包**

Dexto 定位为 agent harness，即把 LLM 编排为有状态、可执行工具的 agent 的中间层：以 YAML 配置定义 agent，内置会话管理、持久记忆、MCP 工具接入（30+ 服务器）、多 agent 子代理派生与人审权限控制。附带的 coding agent 可通过 CLI 直接使用，支持 50+ 模型中途切换与本地模型（Ollama/node-llama-cpp）运行。运行模式覆盖 CLI、headless、Discord/Telegram，并提供 SDK 与 REST/SSE 服务器接口。运行需 Node.js 20+，模型调用需配置 API key 或使用其云服务积分。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- YAML 配置驱动定义 agent，模型与工具可热切换
- MCP 集成接入 30+ 工具服务器，支持子 agent 并发派生
- SDK 暴露 REST/SSE API，可编程启动服务器与后端集成
- 本地模型运行支持 Metal/CUDA/Vulkan GPU 自动检测

## 适用场景

- 搭建可调用工具、跨会话记忆的编码助手
- 将 agent 以 REST API 形式嵌入自有应用后端
- 通过 MCP 协议连接文件、浏览器、API 等工具源
- 需要本地模型隐私运行的 agent 场景

## 场景标签

`Agent 框架` `编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L54: Dexto is an **agent harness**—the orchestration layer that turns LLMs into reliable, stateful agents that can take 
> L227: ## Dexto Agents SDK
> L231: ```bash

## 星数曲线

```mermaid
xychart-beta
    title "truffle-ai/dexto 星数(近 6 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-09", "2026-12-15", "2026-12-28", "2026-12-29"]
    y-axis "stars" 660 --> 664
    line [661, 663, 662, 661, 662, 662]
```

2026-11-30 661 → 2026-12-29 662（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `7b4b45aa0f6b` · [字段定义](../../DATASET.md)*
