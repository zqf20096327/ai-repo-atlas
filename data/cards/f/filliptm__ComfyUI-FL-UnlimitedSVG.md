# filliptm/ComfyUI-FL-UnlimitedSVG

⭐ 19 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/filliptm/ComfyUI-FL-UnlimitedSVG) · 个人维护

**ComfyUI 图像转可编辑 SVG 矢量化节点包**

基于百度 Unlimited-SVG（构建于 DeepSeek-OCR 架构）的 ComfyUI 自定义节点包，将 logo、图标、图表、插画、照片等图像重绘为结构化可编辑 SVG（命名分组、路径、渐变）。提供模型加载、矢量化（含 Best-of-N 重排、循环守卫、颜色/几何修饰）、独立后精修、栅格化与保存 SVG 共 5 个节点。原生重实现编码器与语言模型于 ComfyUI 自身 torch 算子上，使用静态 KV cache 与 CUDA graph 解码，无需 transformers/trust_remote_code/vLLM。需 NVIDIA RTX 30 系列及以上 GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 节点内实时预览：SVG 绘制与代码流式生成同步显示
- 原生移植：静态 KV cache 与 CUDA graph 解码，无需 transformers/vLLM
- 循环守卫检测重复路径回滚 KV cache，Best-of-N 视觉重排
- 可选 LoRA 适配器加载与 DeepSeek-OCR 宽高比分块

## 适用场景

- 把 logo、图标、图表转为可编辑的 SVG 源文件
- 插画工作流中在 ComfyUI 内直接矢量化图像
- 对已有位图做透明度感知的矢量重绘

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3: Image-to-SVG vectorization for ComfyUI, powered by Baidu's Unlimited-SVG. The model redraws any image (logos, icons,
> L21: - **Image to editable SVG**: any `IMAGE` in; batches are vectorized image by image
> L111: - NVIDIA GPU with bf16 support (RTX 30 series or newer), 12 GB VRAM recommended

## 星数曲线

```mermaid
xychart-beta
    title "filliptm/ComfyUI-FL-UnlimitedSVG 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-14", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-25"]
    y-axis "stars" 11 --> 20
    line [12, 14, 16, 15, 17, 18, 17, 18, 19, 19]
```

2026-12-04 12 → 2026-12-25 19（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `324afc5013a1` · [字段定义](../../DATASET.md)*
