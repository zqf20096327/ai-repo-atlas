# Ninnix/q36

⭐ 122 · C · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Ninnix/q36) · 个人维护

**面向 AMD BC-250 与 Apple Silicon 的本地模型推理引擎**

QuarkStar（仓库名 q36）是针对特定模型的自包含本地推理引擎，运行 Qwen4-35B-A3B、Qwen3.8-27B、Muse Glimmer 1.5、Inkling 2 Mini 等项目自带的 GGUF 权重，明确表示不是通用 GGUF runner。提供 Vulkan（Linux，主测设备为 AMD BC-250）与 Metal（Apple Silicon M1+）两条图执行路径，附 CPU 参考运行时；包含 CLI 多轮对话、内置文件/搜索/shell/网页工具的原生编码 agent、OpenAI 兼容 HTTP server、SSD 流式读取、推测解码与视觉输入。从源码构建，Windows 目前不支持构建。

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

- 针对 BC-250（Vulkan/RADV）与 Apple Silicon（Metal）的模型专用图执行路径
- 内置编码 agent，工具覆盖文件、搜索、shell、进程与网页，会话可保存/恢复
- SSD streaming 支持在 16 GB 内存甚至 8 GB Mac 上运行模型
- 提供 q36-server（默认监听 127.0.0.1:8000）供 Pi、OpenCode、Claude Code 等客户端接入

## 适用场景

- 在 $150 的 BC-250 机器上本地运行 35B 级模型
- 在 Apple Silicon 上运行同一套 CLI、agent 与评测/基准工具
- 本地编码 agent 直接修改项目代码并执行 QA
- 通过 HTTP server 为外部客户端提供 API 接入

## 场景标签

`推理引擎` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **QuarkStar** is a small native inference engine for **Qwen4-35B-A3B**.
> L9: The main paths are model-specific Vulkan and Metal graph executors with
> L10: Q36-specific loading, prompt rendering, tool calls, KV state, HTTP server,

## 星数曲线

```mermaid
xychart-beta
    title "Ninnix/q36 星数(近 17 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 86 --> 122
    line [89, 90, 92, 96, 97, 99, 100, 102, 104, 105, 106, 109, 110, 112, 117, 119, 119]
```

2026-12-03 89 → 2027-01-02 119（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `12518864e086` · [字段定义](../../DATASET.md)*
