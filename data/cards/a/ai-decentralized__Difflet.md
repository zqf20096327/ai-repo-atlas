# ai-decentralized/Difflet

⭐ 166 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/ai-decentralized/Difflet) · 组织维护

**多加速器上的扩散 Transformer 推理引擎，提供 CLI 与 OpenAI 兼容服务**

Difflet 提供扩散 Transformer（FLUX、Qwen-Image、Wan、HunyuanVideo、LTX-2、MiniMax-H3）从下载、编译、缓存到多设备执行的完整生命周期，支持 NVIDIA GPU、AWS Trainium（AOT 与原生 PyTorch 两后端）和实验性 Cloud TPU。核心机制是后端中立算子层 difflet.ops，各加速器各自实现；提供 CLI、OpenAI 兼容常驻服务与镜像 diffusers 的 Python API 三个入口，支持 TP/CP/SP/CFG-parallel/DP 等并行方式与 TeaCache 步跳过。ROCm 为 Planned；CPU 后端仅用于测试。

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

- 一套 CLI/API/服务运行于 GPU、Trainium 与 TPU 三类加速器
- 后端中立算子层 difflet.ops，一次编写多后端执行
- 支持 TP、CP（all-gather/ring/ulysses）、SP、CFG-parallel、DP 多种并行
- OpenAI 兼容常驻服务器与 JSONL 批量推理、内容寻址编译缓存

## 适用场景

- 在 AWS Trainium 上运行文生图/文生视频模型的推理
- 用一条命令在 NVIDIA GPU 上生成图像或视频
- 部署 OpenAI 兼容的图像/视频生成 HTTP 服务

## 场景标签

`图像生成` `视频生成` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L4: **Run diffusion transformers on NVIDIA GPUs, AWS Trainium and (experimentally) Cloud TPU: FLUX, Qwen-Image, Wan, Hun
> L35: Difflet handles the full lifecycle of a diffusion model: model download, compilation where the
> L48: Three entry points share one engine:

## 星数曲线

```mermaid
xychart-beta
    title "ai-decentralized/Difflet 星数(近 16 点)"
    x-axis ["2026-11-19", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 0 --> 181
    line [10, 11, 20, 31, 38, 50, 58, 70, 97, 105, 113, 118, 127, 148, 152, 166]
```

2026-11-19 10 → 2026-12-18 166（+156）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `95ac3667752b` · [字段定义](../../DATASET.md)*
