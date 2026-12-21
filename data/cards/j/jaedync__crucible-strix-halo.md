# jaedync/crucible-strix-halo

⭐ 150 · C++ · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/jaedync/crucible-strix-halo) · 个人维护

**面向 AMD Strix Halo 的本地 LLM 推理引擎，提供 OpenAI/Anthropic API**

针对 AMD Ryzen AI Max+ 395（gfx1151）单 GPU 架构的推理引擎，用 C++20/HIP 与 Rust 实现，加载 EXL3 与 MXFP4/Q8_G64 格式插件，通过精确投机解码（MTP/DFlash2）服务 Qwen4、GLM-5.3、DeepSeek-V4.1 等模型。提供 OpenAI Chat/Responses 与 Anthropic Messages API，支持流式、工具、视觉、LoRA 及最多 16 个并发会话，附带分层内存与 SSD KV 缓存、多模型网关 Kiln。脚本一键安装或源码编译（需 ROCm 10.2），README 声明为研究软件，仅支持一种 GPU 架构。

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

- 精确投机解码：目标模型验证每个草稿 token
- OpenAI Chat/Responses 与 Anthropic Messages API，含流式、工具、视觉、LoRA
- 分层内存与 SSD KV 缓存支持跨重启的多轮对话恢复
- Kiln 多模型仪表盘与网关

## 适用场景

- 在 AMD Strix Halo APU 上本地运行大型量化模型
- 为本地开发环境提供 OpenAI/Anthropic 兼容推理服务
- 在同一硬件上通过网关切换服务多个模型

## 场景标签

`推理引擎` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: A native C++/HIP and Rust inference engine for AMD Strix Halo (`gfx1151`), serving OpenAI and Anthropic APIs with ex
> L114: - OpenAI Chat, OpenAI Responses, and Anthropic Messages APIs with streaming, tools, reasoning effort, vision (`--n

## 星数曲线

```mermaid
xychart-beta
    title "jaedync/crucible-strix-halo 星数(近 25 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 24 --> 161
    line [35, 38, 41, 44, 47, 48, 49, 50, 51, 53, 56, 58, 60, 68, 72, 75, 77, 78, 80, 83, 86, 90, 114, 138, 150]
```

2026-11-22 35 → 2026-12-21 150（+115）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `dd2b5011afe7` · [字段定义](../../DATASET.md)*
