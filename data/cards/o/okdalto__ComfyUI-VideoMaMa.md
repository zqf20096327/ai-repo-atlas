# okdalto/ComfyUI-VideoMaMa

⭐ 67 · Python · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/okdalto/ComfyUI-VideoMaMa) · 个人维护

**ComfyUI 节点：用 VideoMaMa 做遮罩引导的视频抠像**

将 VideoMaMa 视频抠像模型接入 ComfyUI 的自定义节点集。包含三个节点：Pipeline Loader 加载 Stable Video Diffusion 的图像编码器、VAE 与 VideoMaMa UNet（支持 fp16/bf16、CPU offload、xformers/sdpa 注意力）；Sampler 将粗遮罩逐帧生成为 matte；SAM2 Video Mask Generator 可选，提供首帧点选器（左右键标记前景/背景）跟踪生成遮罩。模型首次运行时从 Hugging Face 自动下载到 ComfyUI/models/VideoMaMa。限制：所有帧一次过 UNet，显存随分辨率与帧数增长。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 遮罩引导的视频抠像：粗遮罩逐帧生成 matte
- SAM2 点选器节点（可选）：首帧点选跟踪生成遮罩
- 模型首次使用时自动从 Hugging Face 下载
- fp16/bf16、CPU offload、VAE 分块编码等显存控制选项

## 适用场景

- 对视频主体做逐帧抠像并导出带遮罩的视频
- 用 SAM2 点选方式快速为目标物体生成遮罩
- 在 ComfyUI 工作流中串联抠像与其他视频处理节点

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3: ComfyUI nodes for VideoMaMa: mask-guided video matting, with a SAM2 node and a point selector for making the input m
> L69: Turns a rough mask into a matte for every frame.

## 星数曲线

```mermaid
xychart-beta
    title "okdalto/ComfyUI-VideoMaMa 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 66 --> 68
    line [67, 67]
```

2026-12-25 67 → 2026-12-26 67（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `446f1b7bc81f` · [字段定义](../../DATASET.md)*
