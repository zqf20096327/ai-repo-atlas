# OrbiqLabs/orbiq-audio-engine

⭐ 22 · C++ · NOASSERTION · 推送 2026-12-09 · [GitHub](https://github.com/OrbiqLabs/orbiq-audio-engine) · [官网](https://huggingface.co/OrbiqProject/drama-3-OMOE) · 组织维护

**在6GB GPU上实时运行Fish Drama-3语音克隆的C++/CUDA推理引擎**

面向 `.omoe` 量化稀疏 MoE 模型的 C++20/CUDA 运行时，当前运行 Fish Audio Drama-3（35.9B 参数、256 专家的语音模型），支持零样本语音克隆，在 6 GB RTX 2060 上可达 3.4 倍实时（73 tok/s）。关键机制包括按 VRAM 分级（H/M/S）的显存分层、热点专家 LFU 缓存加 PCIe 冷专家流式加载、CUDA Graph 解码与连续批处理、无需校准数据的 OQ2_M 2-bit 量化。目标机无需 PyTorch 与 CUDA Toolkit，仅需 NVIDIA 驱动。限制：需要 sm_75 及以上 NVIDIA GPU，预编译二进制覆盖 Windows/Linux x64，权重需另行从 Hugging Face 下载。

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

- C++20/CUDA 运行时，目标机无需 PyTorch 与 CUDA Toolkit，仅需 NVIDIA 驱动
- 6 GB 显存运行全部 256 专家：LFU 热专家缓存 + PCIe 冷专家流式加载
- 四种接入方式：Python SDK、orbiq-cli、OpenAI 兼容 HTTP server、C11 共享库
- 按 VRAM 自动选择 H/M/S 显存分层，峰值显存 4,753 MiB

## 适用场景

- 在 6 GB 显存的消费级 GPU 上实时合成 Drama-3 语音
- 用参考音频做零样本语音克隆
- 通过 OpenAI 兼容 HTTP 接口给应用提供 TTS 服务
- 以 C11 库形式把 TTS 嵌入自有程序

## 场景标签

`语音合成` `推理引擎` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L9: A C++20/CUDA runtime for `.omoe` quantized Sparse-MoE models. It runs Fish Audio Drama-3, a 35.9B-parameter, 256-exp
> L21: - **Four ways in.** Python SDK, `orbiq-cli`, an OpenAI-compatible HTTP server, and a C11 shared library.

## 星数曲线

```mermaid
xychart-beta
    title "OrbiqLabs/orbiq-audio-engine 星数(近 4 点)"
    x-axis ["2026-12-12", "2026-12-16", "2026-12-20", "2026-12-23"]
    y-axis "stars" 19 --> 23
    line [20, 21, 22, 22]
```

2026-12-12 20 → 2026-12-23 22（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `7ab1f66fbe92` · [字段定义](../../DATASET.md)*
