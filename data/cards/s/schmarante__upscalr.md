# schmarante/upscalr

⭐ 3 · TypeScript · NOASSERTION · 推送 2026-12-03 · [GitHub](https://github.com/schmarante/upscalr) · [官网](https://schmarante.github.io/upscalr/) · 个人维护

**在浏览器本地运行的图片超分与背景移除工具**

基于 WebGPU 的浏览器端图像处理应用：拖入图片即可获得 2×/4× 放大或去除背景的结果，支持 PNG/JPEG/WebP/AVIF/GIF/BMP 格式。照片、线稿/动漫分别使用不同模型，另有 NAFNet 去模糊；大图按重叠分块处理并平滑拼接，显存不足时自动缩小分块。全部推理在本地 GPU/多线程 WebAssembly 上运行，模型缓存后可离线使用；无 WebGPU 时回退到处理器路径。提供在线 demo 与 npm 构建流程，UI 支持英文和德文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- WebGPU 半精度推理，无 WebGPU 时回退多线程 WebAssembly
- 照片与线稿/动漫分别使用不同模型，支持 2×/4× 放大
- 背景移除可单独或与放大联合使用，保留透明度
- 大图分块处理，显存不足时自动缩小分块

## 适用场景

- 把老照片或插画在本地放大到 2×/4× 而不上传
- 为图片移除背景并保留透明通道
- 修复轻微模糊的软焦照片

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3: AI upscaling and background removal for photos, drawings and illustrations – right in your browser.
> L9: Drop an image into the window, pick photo or drawing and get a sharp, enlarged version in seconds. Everything runs l
> L13: - **Runs on your graphics card (WebGPU)** – half-precision models where the GPU supports them; without WebGPU it fa

## 星数曲线

```mermaid
xychart-beta
    title "schmarante/upscalr 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-20"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-18 3 → 2026-12-20 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `0ae8ce7c8c50` · [字段定义](../../DATASET.md)*
