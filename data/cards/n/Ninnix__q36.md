# Ninnix/q36

⭐ 106 · C · MIT · 推送 2026-12-20 · [GitHub](https://github.com/Ninnix/q36) · 个人维护

**在 AMD BC-250 与 Apple Silicon 上本地运行 Qwen/Inkling 模型的推理引擎**

QuarkStar 是一个面向特定模型的自包含本地推理引擎（非通用 GGUF runner），内置专用 Vulkan 与 Metal 图执行器，覆盖 GGUF 加载、prompt 渲染、tool calls、KV 状态、HTTP 服务器与编码 agent，并附带 GGUF/imatrix/质量/速度工具。主测硬件为 AMD BC-250（16 GB 统一内存），Apple Silicon M1 及以上经 Metal 后端运行，支持 SSD streaming 缓解内存不足。提供 CLI、agent、server 三种形态，项目使用 AI coding agent 辅助开发，处于 alpha 阶段。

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

- 针对 Qwen4-35B-A3B 等模型的 Vulkan/Metal 图执行器
- 内置 q36-agent：文件、搜索、shell、进程、web 工具，无需独立 HTTP 服务
- q36-server 暴露 OpenAI 兼容与 Anthropic 兼容 API
- 支持 MTP/speculative decoding、视觉输入与 directional steering

## 适用场景

- 在 150 美元的 BC-250 机器上本地跑 35B 级模型
- 在 16 GB Apple Silicon 上运行同一套 CLI/agent/server
- 配合 Pi、OpenCode、Claude Code 等客户端做本地推理后端

## 场景标签

`推理引擎` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **QuarkStar** is a small native inference engine for **Qwen4-35B-A3B**.
> L9: Q36-specific loading, prompt rendering, tool calls, KV state, HTTP server,
> L208: `q36-agent` runs inference directly, without a separate HTTP server. It keeps

## 星数曲线

```mermaid
xychart-beta
    title "Ninnix/q36 星数(近 14 点)"
    x-axis ["2026-11-22", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 86 --> 107
    line [87, 88, 89, 90, 92, 96, 97, 99, 100, 102, 104, 105, 106, 106]
```

2026-11-22 87 → 2026-12-21 106（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `b4955a15b975` · [字段定义](../../DATASET.md)*
