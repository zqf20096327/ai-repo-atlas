# sfumato-ai/seppia

⭐ 1,381 · C++ · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/sfumato-ai/seppia) · [官网](https://sfumato-ai.com) · 组织维护

**单二进制 C++20/CUDA 本地 LLM 推理引擎，面向 24 GiB 单卡部署**

以单一二进制形态提供的 C++20/CUDA 推理引擎，无 Python/PyTorch 依赖，支持 Qwen、Mistral、Meta、Thinking Machines 等多款 MoE/稠密模型的 GGUF、NVFP4、FP8、Safetensors 等量化格式。内置 OpenAI 与 Anthropic 兼容的 HTTP 服务端、离线网页聊天界面、7 种 KV 缓存格式（含 2-bit SealKV）、连续批处理与投机解码。仅支持 NVIDIA RTX 30/40/50 系及部分专业卡，Turing 不支持。许可为 BUSL-1.1，年营收/融资达 $1M 以上或提供托管 API 需商业授权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 单二进制 C++20/CUDA 实现，零运行时依赖，无 Python/PyTorch
- 服务 OpenAI /v1/chat/completions、/v1/responses 与 Anthropic /v1/messages 接口
- 7 种 KV 缓存格式与 VRAM/内存/NVMe 三级前缀缓存分层
- 内置离线网页聊天界面，支持视觉上传与 GPU 遥测

## 适用场景

- 在单张 24 GiB RTX 显卡上本地运行大参数 MoE 模型
- 通过 OpenAI/Anthropic 兼容 API 为本地应用提供模型服务
- 低 VRAM 环境下以量化与专家溢出方式加载超大模型
- 离线环境部署带网页界面的私有聊天服务

## 场景标签

`推理引擎` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L1: sfumato seppia: bare-metal C++20 and CUDA LLM inference engine
> L12: `seppia` is a single-binary C++20/CUDA LLM inference engine — no Python, no PyTorch, no external runtime stack, ver
> L129: Single binary serving OpenAI `/v1/chat/completions` and `/v1/responses`, Anthropic `/v1/messages`, `/metrics`, and

## 星数曲线

```mermaid
xychart-beta
    title "sfumato-ai/seppia 星数(近 8 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1091 --> 1382
    line [1115, 1167, 1205, 1237, 1295, 1328, 1358, 1358]
```

2026-12-25 1,115 → 2027-01-02 1,358（+243）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `737fba172f3a` · [字段定义](../../DATASET.md)*
