# ai-decentralized/Difflet

⭐ 218 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/ai-decentralized/Difflet) · 组织维护

**跨加速器运行扩散 Transformer 推理的引擎：GPU/Trainium/TPU 统一 CLI、API 与服务**

为扩散 Transformer 模型（FLUX、Qwen-Image、Wan、HunyuanVideo、LTX-2、MiniMax-H3）提供图像与视频生成推理：通过后端中立的算子接口（difflet.ops）在 NVIDIA GPU、AWS Trainium（AOT 与原生 PyTorch 两种后端）及实验性 Cloud TPU、Furiosa RNGD 上运行。提供三个入口：一次性生成的 CLI、OpenAI 兼容的常驻 HTTP 服务器（difflet serve）、镜像 diffusers 的 Python API（DiffletPipeline）。支持张量/序列/上下文/数据并行、CFG-parallel、TeaCache 加速、多形状编译与 JSONL 批处理。GPU 路径无编译步骤，Trainium 路径首跑 AOT 编译并缓存产物。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一引擎覆盖 CUDA、Trainium（AOT/neuron 原生）、TPU、Furiosa 四类后端
- CLI、OpenAI 兼容服务器、镜像 diffusers 的 Python API 三个入口
- TP/SP/CP/DP/CFG-parallel 多种并行布局与 JSONL 批处理
- 内容寻址的编译产物缓存与多形状 bucket 编译

## 适用场景

- 在 AWS Trainium 上以多种并行方式部署文生图/文生视频模型
- 用 OpenAI 兼容服务器对外提供扩散模型图像视频生成
- 对比同一模型在 GPU 与 TPU 上的推理表现

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L4: **Run diffusion transformers on NVIDIA GPUs, AWS Trainium and (experimentally) Cloud TPU: FLUX, Qwen-Image, Wan, Hun
> L35: Difflet handles the full lifecycle of a diffusion model: model download, compilation where the
> L50: - **`difflet` CLI** — `run` for one-shot generation, or `download → compile → generate` staged.

## 星数曲线

```mermaid
xychart-beta
    title "ai-decentralized/Difflet 星数(近 24 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-28", "2026-12-31"]
    y-axis "stars" 0 --> 238
    line [10, 11, 20, 31, 38, 50, 58, 70, 97, 105, 113, 118, 127, 148, 152, 166, 178, 187, 195, 207, 215, 216, 218, 218]
```

2026-12-01 10 → 2026-12-31 218（+208）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `9c27d1658fd5` · [字段定义](../../DATASET.md)*
