# froggeric/gemini-watermark-and-synthid-remover

⭐ 165 · C++ · MIT · 推送 2026-12-20 · [GitHub](https://github.com/froggeric/gemini-watermark-and-synthid-remover) · 个人维护

**移除 Gemini/Veo/NotebookLM 可见水印与 SynthID 的跨平台 CLI**

命令行工具，处理 Google Gemini、Veo、NotebookLM 生成的图像与视频：对可见水印做逆向 alpha 混合实现精确移除，对 NotebookLM 视频用 MI-GAN 修复（Neural Engine 或 ONNX Runtime CPU），对不可见 SynthID 采用 SDXL img2img 有损重生成，并可无损剥离 C2PA 来源元数据。每个发布包是自包含单二进制，内置模型；SynthID 操作有损且需首次联网下载 4.7–7.3 GB 模型。README 明确说明不检测 SynthID、不消除服务端记录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 可见水印的逆向 alpha 混合精确移除与多水印自动多遍处理
- SynthID 通过 SDXL img2img 有损重生成，强度经 Google 官方验证器校验（默认 0.10/50 步）
- 自包含单二进制，macOS 版签名并公证
- 支持 CoreML/Metal/Vulkan/CPU 多后端与分块 img2img

## 适用场景

- 批量去除 Gemini 生成图片上的可见角标
- 对 Gemini 图片做 SynthID 重生成处理
- 处理 Veo 与 NotebookLM 视频的水印
- 剥离 AI 生成图片的 C2PA 元数据

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L9: `wmr` is a command-line tool that removes **visible** watermarks from images and videos made by Google **Gemini**, *
> L19: |NotebookLM logo + wordmark|NotebookLM videos|Per-scene AI inpaint (MI-GAN on the Neural Engine or ONNX Runtime CPU
> L20: |SynthID (invisible)|Gemini images|Lossy SDXL img2img regeneration|Lossy; validated against Google's official manua

## 星数曲线

```mermaid
xychart-beta
    title "froggeric/gemini-watermark-and-synthid-remover 星数(近 17 点)"
    x-axis ["2026-11-22", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 129 --> 168
    line [132, 135, 136, 141, 143, 145, 146, 148, 149, 156, 159, 160, 161, 163, 164, 165, 165]
```

2026-11-22 132 → 2026-12-21 165（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `dcba91792a1e` · [字段定义](../../DATASET.md)*
