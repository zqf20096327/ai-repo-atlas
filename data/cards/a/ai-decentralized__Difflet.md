# ai-decentralized/Difflet

⭐ 218 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/ai-decentralized/Difflet) · 组织维护

**面向多加速器的扩散 Transformer 推理运行时与推理服务**

提供统一 CLI、Python API 与 OpenAI 兼容 HTTP 服务器三个入口，在同一引擎上运行 FLUX、Qwen-Image、Wan、HunyuanVideo、LTX-2、MiniMax-H3 等文生图/文生视频模型。后端覆盖 NVIDIA CUDA、AWS Trainium（AOT 与原生 torch-neuronx）、实验性 Cloud TPU 与 Furiosa RNGD，支持 TP/SP/CP/CFG-parallel/DP 多种并行布局、内容寻址的编译产物缓存与 TeaCache 步跳过；模型代码通过 backend-neutral 的 difflet.ops 接口编写。CPU 后端仅用于数值测试与 CI，不做生成。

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

- 一个 CLI/API/服务端覆盖 CUDA、Trainium、TPU 等多加速器后端
- 支持 TP、SP、CP、CFG-parallel、DP 五种并行方式
- OpenAI 兼容常驻 HTTP 服务器（/v1/chat/completions 与 Videos API）
- JSONL 批处理与多形状编译产物（--shapes）共享单份权重

## 适用场景

- 在 AWS Trainium 上批量生成文生图/文生视频内容
- 用 OpenAI 兼容接口把视频模型接入现有服务
- 对长序列视频生成做上下文并行切分以降低显存

## 场景标签

`图像生成` `视频生成` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L4: **Run diffusion transformers on NVIDIA GPUs, AWS Trainium and (experimentally) Cloud TPU: FLUX, Qwen-Image, Wan, Hun
> L35: Difflet handles the full lifecycle of a diffusion model: model download, compilation where the
> L48: Three entry points share one engine:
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
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `948a6543fdea` · [字段定义](../../DATASET.md)*
