# Ninnix/q36

⭐ 119 · C · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Ninnix/q36) · 个人维护

**面向 AMD BC-250 与 Apple Silicon 的本地 LLM 推理引擎**

QuarkStar（q36）是一个自包含的本地推理引擎，专门运行项目自带的特定 GGUF 模型（Qwen4-35B-A3B、Qwen3.8-27B、Qwen3.6-35B-A3B、Inkling 2 Mini 等），不作为通用 GGUF runner。提供模型专属的 Vulkan 与 Metal 图执行器，内置 HTTP 服务器、交互式 CLI、原生 coding agent（文件/搜索/shell/网页工具）、视觉输入、投机解码（MTP 头）与方向转向向量。源码构建，Windows 暂不是构建目标，项目自述为 alpha 阶段，模型可能随更优权重出现而被移除。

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

- 针对 Qwen4-35B-A3B 等少数模型的专用推理引擎，非通用 GGUF runner
- Vulkan（Linux/BC-250 主测试设备）与 Metal（Apple Silicon M1+）双原生后端，CPU 作为参考运行时
- 内置 coding agent：文件、搜索、shell、进程、网页工具，支持会话保存/恢复与 SSD 流式加载
- 服务器监听 127.0.0.1:8000，可供 Pi、OpenCode、Claude Code 等客户端接入

## 适用场景

- 在约 $150 的 BC-250 机器上通过 SSD 流式运行本地大模型
- 在 Apple Silicon Mac 上运行同一套 CLI、agent、评测与服务器
- 为本地项目提供带工具调用的编程 agent
- 通过兼容 API 供其他编码客户端接入本地模型

## 场景标签

`推理引擎` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **QuarkStar** is a small native inference engine for **Qwen4-35B-A3B**.
> L8: The main paths are model-specific Vulkan and Metal graph executors with
> L9: Q36-specific loading, prompt rendering, tool calls, KV state, HTTP server,

## 星数曲线

```mermaid
xychart-beta
    title "Ninnix/q36 星数(近 16 点)"
    x-axis ["2026-12-02", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 86 --> 122
    line [89, 90, 92, 96, 97, 99, 100, 102, 104, 105, 106, 109, 110, 112, 117, 119]
```

2026-12-02 89 → 2027-01-01 119（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `ea72bc64550e` · [字段定义](../../DATASET.md)*
