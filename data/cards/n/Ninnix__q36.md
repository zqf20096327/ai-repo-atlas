# Ninnix/q36

⭐ 109 · C · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Ninnix/q36) · 个人维护

**面向 AMD BC-250 与 Apple Silicon 的专用本地推理引擎**

QuarkStar 是一个自包含的本地推理引擎，主打 Qwen4-35B-A3B，同时支持 Qwen3.8-27B、Qwen3.6-35B-A3B、Inkling 2 Mini 等指定模型，明确表示不是通用 GGUF 运行器。核心是针对特定模型的 Vulkan（Linux，主要为 AMD BC-250 调优）与 Metal（Apple Silicon）图执行器，附带 CLI、内置编程 agent、OpenAI/Anthropic 兼容 HTTP 服务器、投机解码、视觉输入与方向转向向量。模型须使用项目自带的 GGUF 文件；当前为 alpha 状态，Windows 无构建目标。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 针对 BC-250 的 Vulkan 调优路径与 Apple Silicon 的 Metal 图执行器
- 内置 q36-agent：文件、搜索、shell、进程、web 工具，无需独立服务器
- q36-server 提供 OpenAI 兼容 Chat/Responses API 与 Anthropic 兼容 Messages API
- 支持 SSD 流式读取 engram、MTP 投机解码与 --vision 视觉输入

## 适用场景

- 在 $150 的 BC-250 机器上以 SSD 流式方式本地跑 35B 级模型
- 在 M1 及以上 Mac 上用同一套 CLI/agent/服务器做本地推理
- 为 Pi、OpenCode、Claude Code 等客户端提供本地兼容 API
- 用内置 agent 在本地模型上执行修测试等编码任务

## 场景标签

`推理引擎` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **QuarkStar** is a small native inference engine for **Qwen4-35B-A3B**.
> L9: Q36-specific loading, prompt rendering, tool calls, KV state, HTTP server,
> L274: `q36-server` exposes OpenAI-compatible chat and Responses APIs and an

## 星数曲线

```mermaid
xychart-beta
    title "Ninnix/q36 星数(近 15 点)"
    x-axis ["2026-11-24", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 85 --> 111
    line [87, 88, 89, 90, 92, 96, 97, 99, 100, 102, 104, 105, 106, 109, 109]
```

2026-11-24 87 → 2026-12-23 109（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `02419c3f6401` · [字段定义](../../DATASET.md)*
