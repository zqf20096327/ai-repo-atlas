# prapaa-ai/agav

⭐ 211 · TypeScript · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/prapaa-ai/agav) · [官网](https://agav.dev) · 组织维护

**终端本地运行的 AI 编码助手，可跨多家模型供应商切换**

单二进制的终端编码 agent：可检查代码、编辑文件、运行测试并验证改动，支持在同一会话中通过 /model、/fast、/deep 切换模型而保留上下文。提供分级权限模式（ask、auto-accept、deny-writes）、基于 OS 原生机制的按工具沙箱（macOS Seatbelt、Linux Bubblewrap、Windows Restricted Token）、成本模式（/cost-efficient）、会话恢复/分支/导出、可复用技能，以及 headless、NDJSON 流式与 JSON-RPC 服务端接口用于 CI/IDE 集成。以 curl 安装脚本或 GitHub Releases 二进制分发，无需 Node.js。README 含基准测试与成本研究数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一会话内切换模型（/model、/fast、/deep），保留会话上下文与工具历史
- OS 级按工具沙箱：macOS Seatbelt、Linux Bubblewrap、Windows Restricted Token
- 成本模式：prompt 缓存复用、修复循环重试上限、计划保留 /compact
- headless、stream-json I/O 与 JSON-RPC app-server 接口用于 CI/SDK/IDE 集成

## 适用场景

- 在终端中让 AI 检查代码、添加回归测试并运行验证
- 混用本地模型与云端前沿模型以控制 API 开支
- 在 CI 或 IDE 中以 headless/流式接口调用编码 agent
- 离线或隔离环境中通过 Ollama/llama.cpp 运行本地模型编码

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: An open-source, single-binary terminal coding agent that runs across Anthropic, OpenAI, Gemini, Vertex AI, OpenRoute
> L20: Agav separates **your coding harness** from **your model vendor**—so you keep one workflow, one permission model, a

## 星数曲线

```mermaid
xychart-beta
    title "prapaa-ai/agav 星数(近 7 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-06", "2026-12-09", "2026-12-18", "2026-12-21", "2026-12-28"]
    y-axis "stars" 203 --> 212
    line [204, 205, 207, 208, 210, 211, 211]
```

2026-11-29 204 → 2026-12-28 211（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `5f56d08877bf` · [字段定义](../../DATASET.md)*
