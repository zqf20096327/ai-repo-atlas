# stuckdrew/pascal-speedup

⭐ 3 · Python · Apache-2.0 · 推送 2026-11-30 · [GitHub](https://github.com/stuckdrew/pascal-speedup) · 个人维护

**让 Pascal GPU（GTX 10xx/P40）跑 SDXL 图像/视频生成的 int8 加速库**

面向缺乏 FP16 硬件与 tensor core 的 Pascal 架构 GPU，将 SDXL UNet 的 Linear 层与注意力替换为手写 DP4A int8 内核；权重一次性量化后存于锁页主机内存并按层流式送入显卡，首次运行用 nvcc+ninja JIT 编译并缓存。通过 ComfyUI 自定义节点与 diffusers 适配器接入，无需改驱动或重训模型；full VAE 解码与 fp32 卷积路径仍走原速。核心为 Apache-2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将 UNet Linear 层与注意力替换为手写 DP4A int8 内核
- int8 权重量化一次后存于锁页主机内存，按层流式传输，约占 2 GB 空闲显存
- 提供 ComfyUI 自定义节点与 diffusers patch 接口两种接入方式
- 支持 Wan 2.2 TI2V 5B 视频生成示例

## 适用场景

- 在 GTX 10 系显卡上跑 SDXL 图像生成提速
- 用 Tesla P40/P102-100 等卡跑扩散模型推理
- 在 ComfyUI 工作流中替换 KSampler 前后的计算路径

## 场景标签

`图像生成` `视频生成` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L20: 2016. Pascal Speedup uses Pascal's Layer to swap the UNet's Linear layers and attention for hand-written DP4A kerne
> L63: Needs Linux, an sm_61 card (GTX 10xx / P102 / P40), PyTorch 2.1-2.14 with CUDA (2.15 drops Pascal), and `nvcc` +
> L73: Workflow: Checkpoint -> (LoRAs) -> **Pascal's Layer** -> KSampler -> **Fast Decode** (TAESDXL), or the normal VAE D

## 星数曲线

```mermaid
xychart-beta
    title "stuckdrew/pascal-speedup 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `f8775cc4fb5c` · [字段定义](../../DATASET.md)*
