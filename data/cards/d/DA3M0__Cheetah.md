# DA3M0/Cheetah

⭐ 66 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/DA3M0/Cheetah) · 个人维护

**本地 LLM 推理引擎：CLI 与 OpenAI 兼容网关**

Rust/C 编写的本地语言模型推理工具，以 CLI 和 OpenAI 兼容 API 网关两种形态提供。运行 Safetensors 格式的 decoder 模型（不支持 GGUF），CPU 原生后端基于 mmap BF16 权重与 AVX2 SIMD，Vulkan 后端面向 GPU；核心机制为 Ant 分层内存——按张量在 VRAM/RAM/Disk 间分页驻留。提供 /v1/chat/completions（SSE 流式、工具调用、API key）、双向 MCP 集成、JSON 结构化输出与图像输入（LLaVA-OneVision，需 image feature）。安装走 shell 安装脚本或源码编译，Windows 尚无安装器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Ant 分层内存：按张量控制 VRAM/RAM/Disk 驻留页
- OpenAI 兼容 API：SSE 流式、工具调用、API key
- 双向 MCP：serve 内置 MCP server，CLI 可作 MCP client 调用工具
- 支持 JSON 结构化输出与图像输入（image feature）

## 适用场景

- 在没有外部 GPU 依赖的本地环境运行中小模型推理
- 为本机 Agent 提供 OpenAI 兼容端点与 MCP 工具调用
- 在低内存设备上通过分层内存策略加载较大模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **Cheetah** is a local language-model CLI and OpenAI-compatible API gateway, written in Rust and C. It runs Safetens
> L11: |🔌 **OpenAI-compatible API**|`/v1/chat/completions` with SSE streaming, tool calls, API keys|
> L12: |🧰 **MCP, both directions**|**Server**: built into `cheetah serve` — the model is exposed at `POST /mcp` for any MC

## 星数曲线

```mermaid
xychart-beta
    title "DA3M0/Cheetah 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-09", "2026-12-13", "2027-01-01"]
    y-axis "stars" 61 --> 67
    line [62, 63, 64, 66, 66]
```

2026-12-03 62 → 2027-01-01 66（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `5992ad177e99` · [字段定义](../../DATASET.md)*
