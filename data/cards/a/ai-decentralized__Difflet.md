# ai-decentralized/Difflet

⭐ 166 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/ai-decentralized/Difflet) · 组织维护

**面向多加速器的扩散 Transformer 推理引擎：统一 CLI/API/服务器**

Difflet 提供在 NVIDIA GPU、AWS Trainium 及实验性 Cloud TPU 上运行扩散 Transformer 模型（FLUX、Qwen-Image、Wan、HunyuanVideo、LTX-2、MiniMax-H3）的推理引擎，覆盖模型下载、按硬件编译、内容寻址缓存与多设备执行。提供三个入口：difflet CLI、OpenAI 兼容 HTTP 服务器、镜像 diffusers 的 Python API。模型代码面向后端中立的 difflet.ops 编写，各加速器提供各自实现；支持 TP/CP/SP/DP/CFG-parallel 等并行方式与 TeaCache 步跳过。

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

- CUDA/Trainium/TPU 三后端统一引擎，自动检测加速器
- CLI、OpenAI 兼容服务器、Python API 三个共享入口
- 支持 TP、CP（all-gather/ring/ulysses）、SP、DP、CFG-parallel 与 JSONL 批处理
- AOT 编译产物缓存与多 shape 桶化编译

## 适用场景

- 在 AWS Trainium 上批量生成文生图/文生视频内容
- 用 OpenAI 兼容服务器常驻提供图像与视频生成服务
- 跨加速器复用同一套模型推理代码

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L4: **Run diffusion transformers on NVIDIA GPUs, AWS Trainium and (experimentally) Cloud TPU: FLUX, Qwen-Image, Wan, Hun
> L50: - **`difflet` CLI** — `run` for one-shot generation, or `download → compile → generate` staged.
> L56: |Backend|`DIFFLET_BACKEND`|Status|Models|Parallelism|Details|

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `59005f2fe48f` · [字段定义](../../DATASET.md)*
