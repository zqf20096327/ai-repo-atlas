# Synapsr/Pelli-Instant

⭐ 36 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Synapsr/Pelli-Instant) · [官网](https://instant.pelli.io) · 组织维护 · 中文 README

**面向摄影师的本地 AI 照片筛选桌面应用**

基于 Tauri 2 的 Mac/Windows 桌面应用：拖入 RAW/JPEG 拍摄文件夹后，本地 ONNX Runtime 模型检测模糊、运动模糊、闭眼、曝光偏差与重复/连拍，分组为 Selected/To review/Rejected，人工可用键盘复核并覆盖 AI 判定。导出 .xmp 星级与色标供 Lightroom/Capture One/Bridge/darktable 使用，或复制选片、归档废片。100% 本地运行、离线可用，免费无限量；Plus 一次性付费提供更高精度模型、AI 搜索与 AI 顾问。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 ONNX Runtime 模型检测模糊、闭眼、曝光与重复并保留连拍最佳帧
- 导出 .xmp 星级/色标/Pick 标记，兼容 Lightroom Classic、Capture One、Bridge、darktable
- 支持 Canon CR2/CR3、Nikon NEF、Sony ARW 等 RAW 格式与 JPEG/PNG/TIFF
- MIT 开源；Plus 提供 1GB 高精度 AI 包与 3.4GB 本地视觉模型的 AI 顾问

## 适用场景

- 婚礼/活动拍摄后快速筛掉废片、保留每组连拍最佳照片
- 把星级和色标直接写入 Lightroom 工作流
- 离线环境下筛选不想上传云端的客户照片
- 多语言界面（20 种语言）下的照片初选与人工复核

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L5: **Free AI photo culling for Mac and Windows. Unlimited, no account, 100 % on your computer.**
> L28: - **100 % local.** The AI models run on your computer with ONNX Runtime, on the processor of Apple Silicon Macs (th
> L31: Pelli Instant is made by the team behind Pelli, the platform where photographers deliver and sell their work. The a

## 星数曲线

```mermaid
xychart-beta
    title "Synapsr/Pelli-Instant 星数(近 20 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 7 --> 38
    line [9, 10, 11, 14, 15, 18, 19, 20, 21, 22, 24, 25, 27, 28, 29, 30, 31, 32, 33, 36]
```

2026-11-24 9 → 2026-12-23 36（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `922dd95d3057` · [字段定义](../../DATASET.md)*
