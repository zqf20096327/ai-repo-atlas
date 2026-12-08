# ai-decentralized/Difflet

⭐ 58 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/ai-decentralized/Difflet) · 组织维护

**跨加速器运行扩散 Transformer 推理的引擎：CLI、Python API 与 OpenAI 兼容服务**

统一运行 FLUX、Qwen-Image、Wan、HunyuanVideo、LTX-2、MiniMax-H3 等扩散 Transformer 模型的推理引擎，覆盖模型下载、按需编译、内容寻址产物缓存与多设备执行。通过 backend-neutral 算子层（difflet.ops）适配 NVIDIA GPU、AWS Trainium（AOT 与原生 torch-neuronx 两种后端）及实验性 Cloud TPU，提供 TP/CP/SP/CFG-parallel/DP 并行、TeaCache 步跳过、JSONL 批处理与常驻 OpenAI 兼容 HTTP 服务三个入口：CLI、Python API（镜像 diffusers）与 serve。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一套 CLI/Python API/OpenAI 兼容服务运行 CUDA、Trainium、TPU 多后端
- 支持 TP、CP（all-gather/ring/ulysses）、SP、CFG-parallel、DP 多种并行布局
- Trainium AOT 编译产物缓存，编译一次后直接加载去噪
- 支持文生图与文生视频（含 MiniMax-H3 带立体声音频的 MP4 输出）

## 适用场景

- 在 AWS Trainium 实例上批量生成图像与视频
- 通过 OpenAI 兼容 HTTP 服务部署扩散模型
- 单机多卡 GPU 上并行运行 Wan/HunyuanVideo 等视频模型

## 场景标签

`图像生成` `视频生成` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L4: **Run diffusion transformers on NVIDIA GPUs, AWS Trainium and (experimentally) Cloud TPU: FLUX, Qwen-Image, Wan, Hun
> L50: - **`difflet` CLI** — `run` for one-shot generation, or `download → compile → generate` staged.
> L56: |Backend|`DIFFLET_BACKEND`|Status|Models|Parallelism|Details|

## 星数曲线

```mermaid
xychart-beta
    title "ai-decentralized/Difflet 星数(近 8 点)"
    x-axis ["2026-11-10", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 6 --> 62
    line [10, 11, 20, 31, 38, 50, 58, 58]
```

2026-11-10 10 → 2026-12-08 58（+48）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `fb944cd7b332` · [字段定义](../../DATASET.md)*
