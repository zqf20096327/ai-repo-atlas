# Synapsr/Pelli-Instant

⭐ 46 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Synapsr/Pelli-Instant) · [官网](https://instant.pelli.io) · 组织维护

**面向摄影师的本地 AI 照片选片工具，自动分拣糊片闭眼重复**

面向摄影师的桌面应用（Tauri 2，macOS Apple Silicon 与 Windows）：拖入 RAW/JPEG 拍摄文件夹后，用 ONNX Runtime 在本机检测模糊、运动模糊、闭眼、曝光偏差与连拍/重复，将照片分为 Selected、To review、Rejected 三组；用户可用键盘复核改判，导出 Lightroom/Capture One/Bridge/darktable 可读的 .xmp 星级与色标，或复制选片、归档废片。免费无账号、完全本地离线运行；可选付费 Plus（一次性付费）提供 Maximum 精度模型、本地视觉模型的 AI 顾问与 AI 搜索。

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

- 本地 AI 检测模糊、闭眼、曝光、连拍/重复并三分组（Selected/To review/Rejected）
- ONNX Runtime 本地推理：Apple Silicon CPU 或 Windows DirectML，离线可用
- 导出 .xmp 星级/色标/Pick 标记，兼容 Lightroom、Capture One、Bridge、darktable
- 支持 Canon/Nikon/Sony/Fujifilm 等 RAW 格式与 20 种语言界面

## 适用场景

- 婚礼/活动拍摄后快速筛掉糊片、闭眼与重复照片
- 为 Lightroom 工作流生成星级、色标与 Pick/Reject 标记
- 连拍分组保留最佳一张，废片归档到子文件夹而不删除

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L5: **Free AI photo culling for Mac and Windows. Unlimited, no account, 100 % on your computer.**
> L24: Pelli Instant sorts a photo shoot for you. Drop a folder of RAW or JPEG files: it flags blurry and shaken photos, c
> L28: - **100 % local.** The AI models run on your computer with ONNX Runtime, on the processor of Apple Silicon Macs (th

## 星数曲线

```mermaid
xychart-beta
    title "Synapsr/Pelli-Instant 星数(近 20 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 17 --> 48
    line [19, 20, 21, 22, 24, 25, 27, 28, 29, 30, 31, 32, 33, 36, 38, 39, 42, 44, 46, 46]
```

2026-12-04 19 → 2027-01-02 46（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `032c04f4cdfc` · [字段定义](../../DATASET.md)*
