# jaedync/crucible-strix-halo

⭐ 138 · C++ · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/jaedync/crucible-strix-halo) · 个人维护

**面向 AMD Strix Halo 的本地 LLM 推理引擎，提供 OpenAI/Anthropic API**

用 C++20/HIP 与 Rust 编写的推理引擎，专门运行在 AMD Ryzen AI Max+ 395（gfx1151）单 GPU 架构上，加载 EXL3 与 MXFP4/Q8_G64 格式模型，通过 MTP/DFlash2 精确投机解码生成文本。内置 OpenAI Chat/Responses 与 Anthropic Messages API 服务器（流式、tools、vision、最多 16 会话）、分层内存+SSD KV 缓存与多模型网关仪表盘。提供一键安装脚本与源码构建两种途径；README 注明无 TLS 无鉴权，仅监听 127.0.0.1，公开绑定需自行配置密钥。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- EXL3 与 MXFP4/Q8_G64 插件加载，服务 Qwen4/GLM-5.3/DeepSeek-V4.1 等模型
- 精确投机解码（MTP 与 DFlash2），目标模型逐 token 校验
- 分层内存与 SSD KV 缓存，支持跨重启的多轮会话恢复
- Kiln 多模型仪表盘与网关

## 适用场景

- 在 96/128 GB 统一内存的 Strix Halo 机器上本地运行大模型
- 为本地应用提供 OpenAI/Anthropic 兼容 API 端点
- 长上下文（最高 1M）多流并发推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: A native C++/HIP and Rust inference engine for AMD Strix Halo (`gfx1151`), serving OpenAI and Anthropic APIs with ex
> L114: - OpenAI Chat, OpenAI Responses, and Anthropic Messages APIs with streaming, tools, reasoning effort, `--vision`, 

## 星数曲线

```mermaid
xychart-beta
    title "jaedync/crucible-strix-halo 星数(近 23 点)"
    x-axis ["2026-11-20", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 28 --> 121
    line [35, 38, 41, 44, 47, 48, 49, 50, 51, 53, 56, 58, 60, 68, 72, 75, 77, 78, 80, 83, 86, 90, 114]
```

2026-11-20 35 → 2026-12-19 114（+79）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `a7dca28366f8` · [字段定义](../../DATASET.md)*
