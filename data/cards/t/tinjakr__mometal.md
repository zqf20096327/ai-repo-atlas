# tinjakr/mometal

⭐ 42 · Objective-C++ · MIT · 推送 2026-12-16 · [GitHub](https://github.com/tinjakr/mometal) · 个人维护

**面向 Apple Silicon 的本地 LLM 推理引擎，ANE+GPU 协同**

用 C++20/Objective-C++/Metal 编写的零运行时依赖推理引擎，针对 Apple Silicon（M1–M5）：prompt prefill 跑在 Apple Neural Engine 上，decode 用加载时生成的 Metal GPU 内核，结合 DFlash 2 无损投机解码与 paged Radix KV 前缀缓存。单个原生二进制同时提供 OpenAI 与 Anthropic 兼容的 HTTP API，冷启动 <0.8s。需要 macOS 15+ 与 Xcode 命令行工具，从源码构建；支持 Qwen4-35B-A3B、Qwen3.8 等 MLX 4-bit 检查点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ANE prefill 与 Metal GPU decode 异构执行，权重单副本共享
- Block-8 DFlash 2 无损投机解码与 DynHorizon 动态验证
- 单二进制提供 OpenAI 与 Anthropic 兼容 API，含流式 reasoning_content、tool calls、vision
- 零运行时依赖：无 Python、无 MLX、无外部 JSON/HTTP 库

## 适用场景

- 在 Apple Silicon Mac 上本地运行 Qwen 系列模型并对外提供 API
- 配合 Open WebUI 搭建本地聊天界面
- 对吞吐有要求的本地代码补全与文本生成场景

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L8: A zero-dependency C++20, Objective-C++, Metal, and Apple Neural Engine (ANE) inference engine for Apple Silicon.
> L10: `mometal` pairs **Apple Neural Engine prompt prefill** with **load-time-generated Metal GPU decode kernels**, **los

## 星数曲线

```mermaid
xychart-beta
    title "tinjakr/mometal 星数(近 9 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 28 --> 43
    line [29, 30, 34, 36, 37, 39, 40, 41, 42]
```

2026-12-03 29 → 2026-12-19 42（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `8b3fd3ad7626` · [字段定义](../../DATASET.md)*
