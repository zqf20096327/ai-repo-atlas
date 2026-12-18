# Ninnix/q36

⭐ 105 · C · MIT · 推送 2026-12-18 · [GitHub](https://github.com/Ninnix/q36) · 个人维护

**面向 AMD BC-250 与 Apple Silicon 的特定模型本地推理引擎**

QuarkStar（q36）是自包含、针对少数固定开源模型（Qwen4-35B-A3B、Qwen3.8-27B、Inkling 2 Mini 等）的本地推理引擎，明确非通用 GGUF 运行时。主路径为模型专用 Vulkan（Linux，主要在 AMD BC-250 上调优）与 Metal（Apple Silicon M1+）图执行器，包含加载、提示渲染、工具调用、KV 状态、HTTP 服务器与编码 agent。使用项目提供的 GGUF 权重，支持 SSD 流式、推测解码与视觉输入。CPU 后端仅作参考调试路径；当前 alpha 质量，不构建 Windows 目标。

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

- 模型专用 Vulkan/Metal 图执行器，CPU 作参考运行时
- 内置 q36-agent：覆盖文件、搜索、shell、进程、网络的编码工具
- q36-server 提供 OpenAI 兼容 Chat/Responses 与 Anthropic 兼容 Messages API
- SSD 流式与压缩 KV 缓存，支持 8/16 GB 内存设备

## 适用场景

- 在约 $150 的 BC-250 设备上本地运行大模型
- Apple Silicon 上运行同一套 CLI/agent/服务器栈
- 接入 Pi、OpenCode、Claude Code 等客户端进行本地推理
- 非交互模式下用 agent 检查测试并修复失败

## 场景标签

`编码 Agent` `推理引擎` · 领域:编码与开发

## 证据(README 行号)

> L3: **QuarkStar** is a small native inference engine for **Qwen4-35B-A3B**.
> L8: The main paths are model-specific Vulkan and Metal graph executors with
> L266: `q36-server` exposes OpenAI-compatible chat and Responses APIs and an

## 星数曲线

```mermaid
xychart-beta
    title "Ninnix/q36 星数(近 14 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-22", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18"]
    y-axis "stars" 82 --> 106
    line [84, 85, 87, 88, 89, 90, 92, 96, 97, 99, 100, 102, 104, 104]
```

2026-11-19 84 → 2026-12-18 104（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `3a2252472dda` · [字段定义](../../DATASET.md)*
