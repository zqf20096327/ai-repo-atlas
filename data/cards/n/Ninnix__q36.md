# Ninnix/q36

⭐ 87 · C · MIT · 推送 2026-11-27 · [GitHub](https://github.com/Ninnix/q36) · 个人维护

**在 Vulkan/Metal 硬件上本地运行 Qwen 专用模型的推理引擎**

QuarkStar 是面向特定模型（Qwen3.6-35B-A3B、Qwen3.8-27B 等）的本地推理引擎，非通用 GGUF 运行器，使用项目自带的 GGUF 权重文件。提供 Vulkan（Linux，主要针对 AMD BC-250 调优）与 Metal（Apple Silicon M1+）两条原生 GPU 路径及 CPU 参考运行时，附带 CLI 多轮对话、内置工具的编程 Agent、OpenAI/Anthropic 兼容 API 服务器、能力回归测试与基准工具。源码构建安装，Windows 目前不支持；项目自述处于 alpha 阶段。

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

- 模型专用 Vulkan 与 Metal 图执行器，含加载、prompt 渲染、tool call 与 KV 状态
- q36-agent 内置文件、搜索、shell、进程与网络工具的本地编程 Agent
- q36-server 暴露 OpenAI 与 Anthropic 兼容 API，支持流式与磁盘 KV 检查点
- 支持 MTP/推测解码、视觉输入与分布式两板 Vulkan pipeline

## 适用场景

- 在 $150 的 BC-250 或 16GB Mac 上本地运行 Qwen 模型
- 本地命令行编程 Agent 处理项目内文件与 shell 任务
- 通过本地 API 服务器接入 Open WebUI 等 UI 或编程客户端

## 场景标签

`推理引擎` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: It is self-contained and deliberately narrow, not a general GGUF runner.
> L8: Q36-specific loading, prompt rendering, tool calls, KV state, HTTP server,
> L266: `q36-server` exposes OpenAI-compatible chat and Responses APIs and an

## 星数曲线

```mermaid
xychart-beta
    title "Ninnix/q36 星数(近 14 点)"
    x-axis ["2026-10-26", "2026-10-27", "2026-10-29", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-22", "2026-11-28"]
    y-axis "stars" 73 --> 88
    line [74, 75, 76, 77, 74, 80, 81, 83, 82, 83, 84, 85, 87, 87]
```

2026-10-26 74 → 2026-11-28 87（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `cada28727ecf` · [字段定义](../../DATASET.md)*
