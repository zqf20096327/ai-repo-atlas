# OrbiqLabs/orbiq-engine

⭐ 20 · C++ · NOASSERTION · 推送 2026-12-09 · [GitHub](https://github.com/OrbiqLabs/orbiq-engine) · [官网](https://huggingface.co/OrbiqProject/drama-3-OMOE) · 组织维护

**为 Fish Audio Drama-3 提供 6 GB 显卡实时 TTS 与语音克隆的 C++/CUDA 运行时**

面向 `.omoe` 量化 Sparse-MoE 模型的 C++20/CUDA 推理运行时，当前运行 Fish Audio Drama-3（35.9B 参数、256 专家、零样本语音克隆），在 6 GB RTX 2060 上以 2.19× 实时解码，峰值显存低于 4,900 MiB。机制上采用热专家 GPU 缓存、冷专家经 PCIe 从 pinned 主存流式加载、OQ2_M 2-bit 量化（无需校准数据）、独立 CUDA 流上的流式 44.1 kHz 音频解码与语音参考前缀缓存。目标机仅需 NVIDIA 显示驱动，无需 PyTorch 或 CUDA Toolkit。提供 Python SDK、CLI、OpenAI 兼容 HTTP 服务与 C11 共享库四种接入方式，预编译二进制覆盖 Windows/Linux x64，另支持 Zig/CMake 源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6 GB 显存承载完整 35.9B 模型：热专家 GPU 缓存 + 冷专家主存流式加载
- OQ2_M 2-bit 量化保留全部 256 专家且无需校准数据
- 流式 44.1 kHz PCM 解码与语音参考前缀缓存，热克隆约 1 秒启动
- Python SDK、CLI、OpenAI 兼容 HTTP 服务、C11 共享库四种接入方式

## 适用场景

- 在 6 GB 显存的消费级 GPU 上本地运行 35.9B TTS 模型
- 零样本语音克隆生成多语言语音
- 通过 OpenAI 兼容 HTTP 接口为应用提供流式语音合成服务
- 以 C11 共享库形式集成到自有 C/C++ 工程中

## 场景标签

`语音合成` `推理引擎` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L9: A C++20/CUDA runtime for `.omoe` quantized Sparse-MoE models. It runs Fish Audio Drama-3, a 35.9B-parameter, 256-exp
> L21: - **Four ways in.** Python SDK, `orbiq-cli`, an OpenAI-compatible HTTP server, and a C11 shared library.
> L87: `response_format` can be `wav` (44.1 kHz, 16-bit mono), `pcm` (chunked 16-bit PCM) or `pcm_f32` (chunked 32-bit flo

## 星数曲线

```mermaid
xychart-beta
    title "OrbiqLabs/orbiq-engine 星数(近 5 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10"]
    y-axis "stars" 8 --> 21
    line [9, 13, 16, 20, 20]
```

2026-12-05 9 → 2026-12-10 20（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `213733ca9551` · [字段定义](../../DATASET.md)*
