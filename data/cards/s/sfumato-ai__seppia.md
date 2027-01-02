# sfumato-ai/seppia

⭐ 1,358 · C++ · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/sfumato-ai/seppia) · [官网](https://sfumato-ai.com) · 组织维护

**单二进制 C++20/CUDA LLM 推理引擎，单卡 24GB 本地运行**

以单一二进制形式提供的 C++20/CUDA LLM 推理引擎，无 Python、PyTorch 等运行时依赖。支持若干 MoE 与稠密模型（含 VLM、1M 上下文），读取 GGUF、Safetensors、NVFP4、FP8、EXL3 等格式；提供 OpenAI 兼容与 Anthropic 兼容的 HTTP 服务接口、内置离线网页聊天界面、KV 缓存量化与多层分级、连续批处理与投机解码。面向在本地 NVIDIA GPU 上运行和提供模型服务的用户。README 自述处于 beta 阶段，v1.0.0 前不视为稳定；许可证为 BUSL-1.1，营收/融资达 $1M 以上或提供托管 API 需商业许可。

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

- 单二进制、零运行时依赖，服务 OpenAI 与 Anthropic 兼容接口及 /metrics、/admin
- KV 缓存量化（fp8/int8/seal4/seal2）与 VRAM/RAM/NVMe 三级前缀分层
- 连续批处理最高 --max-batch 64，多槽投机解码与分块预填充
- 内置离线网页聊天界面，含流式输出、视觉上传与 GPU/吞吐遥测

## 适用场景

- 在单张 24GB RTX GPU 上本地运行大模型聊天服务
- 为本地模型暴露 OpenAI 兼容 API 供应用调用
- 低显存预算下通过量化与专家溢出运行超大 MoE 检查点
- 局域网内带 API key 与零数据保留选项的多租户推理服务

## 场景标签

`推理引擎` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L1: sfumato seppia: bare-metal C++20 and CUDA LLM inference engine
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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `3b6ee6cb1a53` · [字段定义](../../DATASET.md)*
