# Ninnix/q36

⭐ 106 · C · MIT · 推送 2026-12-20 · [GitHub](https://github.com/Ninnix/q36) · 个人维护

**在 AMD BC-250 与 Apple Silicon 上本地运行指定 Qwen/Inkling 模型的推理引擎**

QuarkStar 是自包含的专用推理引擎，为 Qwen4-35B-A3B、Qwen3.8-27B、Inkling 2 Mini 等少数模型提供模型特定的 Vulkan/Metal 图执行器，配套 GGUF 权重下载脚本（含 SHA-256 校验）、多轮交互 CLI、HTTP 服务器（OpenAI 兼容 API）与内置编码 agent（文件/搜索/shell/网络工具、会话持久化）。非通用 GGUF 运行器，面向 16 GB 至 32 GB 内存的低价设备，支持 SSD 流式加载与投机解码。项目声明处于 alpha 阶段，主要由 AI 编码代理辅助开发，Windows 暂不支持。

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

- 模型特定的 Vulkan 与 Metal 图执行器，含 CPU 参考运行时
- 内置编码 agent，工具覆盖文件、搜索、shell、进程与网络
- SSD 流式加载与压缩 KV 缓存，支持 8 GB Mac 运行
- q36-server 提供 OpenAI 兼容 chat 与 Responses API

## 适用场景

- 在 $150 的 BC-250 设备上本地运行 35B 级模型
- 在 Apple Silicon 上运行本地 CLI、agent 与推理服务
- 让编码 agent 直接在本地模型上执行修复任务
- 为 Pi、OpenCode、Claude Code 等客户端提供本地推理后端

## 场景标签

`推理引擎` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **QuarkStar** is a small native inference engine for **Qwen4-35B-A3B**.
> L9: Q36-specific loading, prompt rendering, tool calls, KV state, HTTP server,
> L274: `q36-server` exposes OpenAI-compatible chat and Responses APIs and an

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `3510c2b6caa7` · [字段定义](../../DATASET.md)*
