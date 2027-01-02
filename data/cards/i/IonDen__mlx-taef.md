# IonDen/mlx-taef

⭐ 13 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/IonDen/mlx-taef) · 个人维护 · 中文 README

**Apple Silicon 上的扩散模型潜空间微型解码器库，实时预览生成图**

将 madebyollin 的 TAESD 系列微型自编码器移植到 MLX，并提供 taew2.1 移植版，把 mflux 等图像生成过程中间潜空间解码为可查看图片。提供 7 个变体对应 SD1.x、SDXL、FLUX.1、FLUX.2 Klein、Z-Image、Qwen-Image、Krea 2，解码耗时约 30 ms、内存占用为完整 VAE 的一小部分。通过 LivePreviewCallback 接入 mflux 每若干步保存预览；首次调用下载并转换权重后缓存复用。仅运行于 Apple Silicon，需 Python 3.11+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 7 个解码变体覆盖 SD1.x/SDXL/FLUX.1/FLUX.2 Klein/Z-Image/Qwen-Image/Krea 2
- 解码约 30 ms，对比完整 VAE 约 0.3 s（M1 Max, 512×512）
- LivePreviewCallback 集成 mflux，按步数间隔保存预览图
- 直接调用小解码器实现低内存解码（decode_flux_latent.py）

## 适用场景

- 用 mflux 生成图像时逐步查看图像成形过程
- 内存受限时用小解码器替代完整 VAE 解码
- 为多个扩散模型家族复用统一解码 API

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L9: Image models such as FLUX show nothing until the last of many steps. `mlx-taef` is a set of tiny decoders, written f
> L96: mlx-taef ports madebyollin's TAESD family of tiny autoencoders to MLX, plus a port of taew2.1 for Qwen-Image and Kr
> L100: |`TAESD`|4|Stable Diffusion 1.x|madebyollin/taesd|

## 星数曲线

```mermaid
xychart-beta
    title "IonDen/mlx-taef 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-03 13 → 2027-01-02 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `69b24c91b94c` · [字段定义](../../DATASET.md)*
