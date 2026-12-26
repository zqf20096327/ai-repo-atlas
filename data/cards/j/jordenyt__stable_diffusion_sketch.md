# jordenyt/stable_diffusion_sketch

⭐ 131 · Java · GPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/jordenyt/stable_diffusion_sketch) · 个人维护

**安卓绘图客户端：连接自己的 ComfyUI 生成 AI 图像**

一款 Android 应用，用户在手机/平板上手绘草图，通过 ComfyUI Restful API Gateway（ComfyuiGW）提交到自建 ComfyUI 服务器生成图像。应用本身不嵌入任何 Stable Diffusion 后端，仅从网关拉取已发布的工作流模式（txt2img/img2img/inpainting），填充提示词、草图、遮罩等占位参数后提交任务并轮询进度、取回结果。支持参考图引导、LoRA 选择器、批量生成、AI 提示词扩写工作流，以及设置页的网关地址与后端服务控制。前置条件为服务器上运行 ComfyUI 与 ComfyuiGW，Android 8.0 及以上；提供 APK 下载与源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 手绘草图转 AI 图像：支持 txt2img、img2img、inpainting、参考图引导、放大与视频等工作流
- 通过 ComfyuiGW 网关接入任意已发布的 ComfyUI 工作流，应用不内嵌推理后端
- AI Prompt 功能可调用网关上的文本/视觉工作流扩写或改写提示词
- 多层级参数覆盖：工作流 JSON、服务器默认、应用设置与逐次运行覆盖，含可搜索 LoRA 选择器

## 适用场景

- 在手机或平板上画画并用自建 ComfyUI 服务器生成图像
- 对草图做 inpainting 修补或以参考图引导生成
- 在同一网关下切换多种已发布的 ComfyUI 工作流和 LoRA

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: Sketch on your Android phone or tablet and turn your drawing into an AI image. The app talks to ComfyUI through the 
> L21: - ✨ **AI generation** — text-to-image, image-to-image (sketch), inpainting, reference-guided generation, upscaling,
> L59: The app does not embed any Stable Diffusion backend. It fetches published **modes** from the gateway, fills the mod

## 星数曲线

```mermaid
xychart-beta
    title "jordenyt/stable_diffusion_sketch 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-15", "2026-12-25", "2026-12-26"]
    y-axis "stars" 127 --> 132
    line [128, 129, 130, 131, 131]
```

2026-11-27 128 → 2026-12-26 131（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `61ea4f1c5560` · [字段定义](../../DATASET.md)*
