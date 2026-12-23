# froggeric/gemini-watermark-and-synthid-remover

⭐ 165 · C++ · MIT · 推送 2026-12-21 · [GitHub](https://github.com/froggeric/gemini-watermark-and-synthid-remover) · 个人维护

**跨平台 CLI：去除 Gemini/Veo/NotebookLM 生成的图像与视频水印**

wmr 是一个 C++20 编写的命令行工具，处理 Google Gemini、Veo、NotebookLM 生成内容的水印：对可见水印做逆向 alpha 混合精确去除，对 NotebookLM 视频用 MI-GAN 模型（CoreML/ONNX Runtime）修补，对隐形 SynthID 用 SDXL img2img 有损再生清除，并可无损剥离 C2PA 来源元数据。每个发布包为自包含单二进制，模型在首次使用时从 Hugging Face 下载并缓存；工具不做 SynthID 检测，且声明无法删除服务端记录。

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

- 可见水印逆向 alpha 混合精确去除（Gemini/Veo/NotebookLM）
- SynthID 经 SDXL img2img 有损再生清除，默认强度经 Google 官方验证器校验
- 自包含单二进制发布，macOS 包经 Developer ID 签名与公证
- C2PA/AI 来源元数据容器级无损剥离

## 适用场景

- 清理 Gemini 生成图片上的菱形 logo 水印
- 去除 Veo/NotebookLM 视频水印并做批量目录处理
- 对含 SynthID 的图片执行有损再生以清除隐形水印
- 剥离 AI 生成图像的 C2PA 来源元数据

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L9: `wmr` is a command-line tool that removes **visible** watermarks from images and videos made by Google **Gemini**, *
> L19: |NotebookLM logo + wordmark|NotebookLM videos|Per-scene AI inpaint (MI-GAN on the Neural Engine or ONNX Runtime CPU
> L20: |SynthID (invisible)|Gemini images|Lossy SDXL img2img regeneration|Lossy; validated against Google's official manua

## 星数曲线

```mermaid
xychart-beta
    title "froggeric/gemini-watermark-and-synthid-remover 星数(近 17 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23"]
    y-axis "stars" 129 --> 168
    line [132, 135, 136, 141, 143, 145, 146, 148, 149, 156, 159, 160, 161, 163, 164, 165, 165]
```

2026-11-24 132 → 2026-12-23 165（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `54726968e831` · [字段定义](../../DATASET.md)*
