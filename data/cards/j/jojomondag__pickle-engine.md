# jojomondag/pickle-engine

⭐ 3 · C++ · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/jojomondag/pickle-engine) · 个人维护

**单张 RTX 5090 上运行 Qwen4-35B-A3B 的自优化 CUDA 推理引擎**

qwengine 的研究分支（Apache-2.0），用 C++20/CUDA 实现，在单张 NVIDIA RTX 5090（Blackwell sm_120a，32 GB VRAM）上加载并推理 Qwen4-35B-A3B。直接读取 Hugging Face safetensors 权重，40 层 NVFP4 路由专家驻留 VRAM，20.5 GB FP8 PLE n-gram 表通过 mmap 放置在主机内存；默认启用 DFlash2 块扩散投机解码，可切换 MTP，支持 256K 上下文。提供 OpenAI 兼容 HTTP 服务（流式 /v1/chat/completions）、CLI 与基准工具，通过长循环实验组合解码/prefill 策略。仅支持 Linux x86_64 与 Blackwell GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 直接加载 Hugging Face safetensors，无需离线重打包，冷加载约 4 秒
- 原生 DFlash2 块扩散投机解码，替换 MTP 时少占 0.44 GiB VRAM
- OpenAI 兼容 HTTP 服务：流式 chat/completions、reasoning 分流、工具调用解析、多轮 KV 前缀快照
- CLI 管理 systemd 用户服务（start/stop/status/update）

## 适用场景

- 在单张 RTX 5090 上本地部署 Qwen4-35B-A3B 并提供 OpenAI 兼容 API
- 测试 DFlash2 与 MTP 投机解码在不同工作负载下的表现
- 在 32 GB VRAM 内运行 256K 上下文的推理实验

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: > PickleEngine: a research fork of qwengine (Apache-2.0) that aims to combine the best decode, prefill and prose spe
> L5: A C++20 / CUDA inference engine for **Qwen4-35B-A3B** (`satellitedown/Qwen4-35B-A3B-NVFP4-Abliterated`, built on Hes
> L18: - **OpenAI-compatible HTTP server (`qwengine-serve`)**: Streaming `/v1/chat/completions`, `/v1/models`, `/health`, 

## 星数曲线

```mermaid
xychart-beta
    title "jojomondag/pickle-engine 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-10"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-09 3 → 2026-12-10 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `22860b888abc` · [字段定义](../../DATASET.md)*
