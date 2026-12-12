# simiscoool-afk/adamantium

⭐ 3 · C++ · MIT · 推送 2026-12-10 · [GitHub](https://github.com/simiscoool-afk/adamantium) · 个人维护

**面向消费级 NVIDIA 卡的本地推理引擎：在 Ada/Ampere 上运行 Qwen3.8-Flash-Next**

本地推理引擎，为 Qwen3.8-Flash-Next 混合专家模型提供推理服务，目标硬件为 Ada Lovelace（RTX 40 系）与 Ampere（RTX 30 系）消费级显卡；装不进 VRAM 的专家可驻留系统内存或第二块 GPU。以 OpenAI 与 Anthropic 兼容 API 提供 chat completions、messages、tokenize 等端点，附 Web 控制台与 Prometheus 指标。为 Adamant 的 fork（上溯 Strata→Basalt→Adamant→Adamantium），仅面向 Ada/Ampere，不携带上游的 Blackwell 路径。状态为早期开发，Linux 与 Windows 平台，提供预编译发行包或从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 专家分层驻留：VRAM 不足的专家存于系统内存或第二块 GPU
- OpenAI 与 Anthropic 兼容 API，含 tools、流式、图像输入
- 内置 MTP draft 推测解码，README 附 tok/s 实测数据
- Web 控制台、Prometheus /metrics 与 SSE 状态/日志流

## 适用场景

- 在 RTX 30/40 系工作站上本地运行 Qwen3.8-Flash-Next MoE 模型
- 用 OpenAI/Anthropic 兼容 API 为本地客户端提供推理后端
- 单机多卡（3080 Ti + 3060）组合运行超出单卡显存的 MoE 模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L10: Adamantium is a local inference engine for the **Qwen3.8-Flash-Next** mixture-of-experts model, built for consumer
> L13: workstation behind an OpenAI- and Anthropic-compatible API.
> L99: `/v1/chat/completions` (OpenAI: tools, streaming, images), `/v1/messages` and `/v1/messages/count_tokens`

## 星数曲线

```mermaid
xychart-beta
    title "simiscoool-afk/adamantium 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-10 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `3b6fa2406e3c` · [字段定义](../../DATASET.md)*
