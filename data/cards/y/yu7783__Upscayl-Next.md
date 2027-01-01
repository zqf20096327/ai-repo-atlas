# yu7783/Upscayl-Next

⭐ 36 · TypeScript · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/yu7783/Upscayl-Next) · [官网](https://yu7783.github.io/Upscayl-Next/) · 个人维护

**Windows 本地 AI 图像与视频放大工具，最高 16 倍**

基于 Electron 的 AI 放大应用，Upscayl 的 Windows 向分支。支持单张或整个文件夹的图像放大（最高 16x、保留透明度）、视频与 GIF/CBZ 漫画放大、多模型并排比较、任务队列、右键菜单调用与命令行自动化。内置 NCNN Vulkan 模型，应用内模型目录可下载经 SHA-256 校验的模型，可选安装 HAT/DAT/SUPIR 的 PyTorch/ONNX 后端及 GFPGAN 人脸修复。所有处理在本机运行，图像不上传；需 Vulkan 兼容 GPU，视频/GIF 功能依赖 FFmpeg。仅发布 Windows 安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 图像/视频/GIF/CBZ 本地放大，最高 16x，支持批处理与队列
- 多模型同图对比（Slider/Grid/Lens 视图）
- 应用内模型目录，模型经 SHA-256 校验，支持自定义 NCNN 模型
- 提供 CLI 自动化与可选 HAT/DAT/SUPIR/GFPGAN 后端

## 适用场景

- 放大模糊的老照片或动漫插图
- 将低分辨率动漫视频提升到更高分辨率
- 批量处理整个文件夹的图片并用多模型比较效果

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3: **Make images and videos sharper and larger with AI, right on your Windows PC**
> L42: |🖼 **Images**|Upscale one image or a whole folder, subfolders included, up to 16x. Transparency is preserved|
> L55: Everything runs on your own PC. Your images are not uploaded.

## 星数曲线

```mermaid
xychart-beta
    title "yu7783/Upscayl-Next 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 35 --> 37
    line [36, 36]
```

2026-12-30 36 → 2027-01-01 36（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `c3a60c0f063a` · [字段定义](../../DATASET.md)*
