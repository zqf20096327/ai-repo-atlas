# shawnshekari/strixite

⭐ 134 · C++ · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/shawnshekari/strixite) · [官网](https://huggingface.co/wemoh/Qwen3.8-Flash-Next-strixw) · 个人维护

**在 AMD Strix Halo 上本地运行 Qwen 模型的自研推理引擎**

用 HIP 从零编写的 LLM 推理引擎，仅面向 AMD Strix Halo（gfx1151）单一平台与 Qwen3.8-Flash-Next / Qwen4-35B-A3B 两款模型，全部内核手写、不依赖 llama.cpp/ggml 或厂商库。提供 OpenAI 兼容服务器（chat completions 与 Responses API，支持流式、工具调用、图像输入、多token预测、RAM/磁盘提示缓存），v0.8.0 起默认模型为 Qwen4-35B-A3B。需 Linux、128GB（或 96GB 配特定内核参数）统一内存并从源码编译，也提供容器镜像。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容服务器：chat completions 与 Responses API（HTTP/WebSocket）
- 单卡支持 512k×2 或 1M token 上下文，8-bit KV 缓存
- 支持 PNG/JPEG/WebP 等图像输入与多token预测
- 提供 podman/docker 容器镜像，含 ROCm 运行时

## 适用场景

- 在 Strix Halo 迷你主机上本地部署长上下文 Qwen 模型
- 为编码 agent 提供本地长对话推理服务
- 学习 HIP GPU 内核编写的参考实现

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L99: strixite is an LLM inference engine I wrote from scratch in HIP for exactly one chip and one model family:
> L113: - **OpenAI-compatible server** - chat completions and the Responses API (over HTTP and WebSocket), with streaming,

## 星数曲线

```mermaid
xychart-beta
    title "shawnshekari/strixite 星数(近 15 点)"
    x-axis ["2026-12-02", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 109 --> 136
    line [111, 112, 113, 114, 115, 121, 124, 125, 127, 129, 130, 131, 133, 134, 134]
```

2026-12-02 111 → 2027-01-01 134（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `b0b07d87d829` · [字段定义](../../DATASET.md)*
