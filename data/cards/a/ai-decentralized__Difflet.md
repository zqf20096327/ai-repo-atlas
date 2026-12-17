# ai-decentralized/Difflet

⭐ 152 · Python · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/ai-decentralized/Difflet) · 组织维护

**在 GPU/Trainium/TPU 上运行扩散 Transformer 的推理引擎**

面向 FLUX、Qwen-Image、Wan、HunyuanVideo、LTX-2、MiniMax-H3 等扩散 Transformer 的多加速器推理运行时，覆盖模型下载、按需编译、内容寻址缓存与多设备执行。模型代码基于后端中立算子面（difflet.ops）编写，各加速器提供实现。提供三个入口：CLI（一次性生成或 download→compile→generate 分阶段）、OpenAI 兼容的常驻 HTTP 服务、镜像 diffusers 的 Python API。支持 TP/CP/SP/CFG-parallel/DP 等并行方式与 TeaCache 步跳过；CPU 后端仅用于数值测试与 CI，不用于生成。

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

- 同一引擎支持 NVIDIA GPU、AWS Trainium2/3 与 Cloud TPU（实验性）三种后端
- CLI、OpenAI 兼容服务器与镜像 diffusers 的 Python API 三入口共用引擎
- 支持 TP/CP/SP/CFG-parallel/DP 并行与多形状编译、JSONL 批处理
- 支持 FLUX.1-dev、Qwen-Image、Wan 2.1/2.2、HunyuanVideo、LTX-2、MiniMax-H3 等文生图/文生视频模型

## 适用场景

- 在 AWS Trainium 实例上批量生成图片与视频
- 通过 OpenAI 兼容接口对外提供扩散模型服务
- 在多卡 GPU 上用数据并行/CFG 并行提升吞吐

## 场景标签

`图像生成` `视频生成` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L4: **Run diffusion transformers on NVIDIA GPUs, AWS Trainium and (experimentally) Cloud TPU: FLUX, Qwen-Image, Wan, Hun
> L35: Difflet handles the full lifecycle of a diffusion model: model download, compilation where the
> L48: Three entry points share one engine:

## 星数曲线

```mermaid
xychart-beta
    title "ai-decentralized/Difflet 星数(近 15 点)"
    x-axis ["2026-11-18", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 0 --> 166
    line [10, 11, 20, 31, 38, 50, 58, 70, 97, 105, 113, 118, 127, 148, 152]
```

2026-11-18 10 → 2026-12-17 152（+142）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `f356b411268a` · [字段定义](../../DATASET.md)*
