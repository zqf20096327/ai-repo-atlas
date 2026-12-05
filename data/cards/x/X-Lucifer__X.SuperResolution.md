# X-Lucifer/X.SuperResolution

⭐ 121 · C# · 推送 2026-11-30 · [GitHub](https://github.com/X-Lucifer/X.SuperResolution) · 个人维护 · 中文 README

**本地离线的 AI 图片超分辨率桌面工具（Windows）**

基于 Avalonia 与 NCNN-Vulkan 的 Windows 桌面应用，提供 Waifu2x、Real-ESRGAN、SRMD 三种增强引擎，在本地完成图片放大、降噪与细节增强，无需联网。支持批量任务队列（1–4 条并发）、PNG/JPG/WEBP 输出配置、GPU 设备与分块等性能参数、运行记录与系统托盘。发行版为 GitHub Release 的绿色版（NativeAOT，免装 .NET）和 NSIS 安装包；Full 版含全部内置模型，Thin 版需自备模型；也可用 .NET 10 SDK 从源码构建。目标机器需支持 Vulkan 的 GPU 与 x64 显卡驱动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Waifu2x、Real-ESRGAN、SRMD 三种本地增强引擎，处理无需联网
- 批量任务队列，可同时运行 1–4 条任务并查看进度与耗时
- 可选 GPU 设备、分块大小、线程配置与 TTA
- Full/Thin 绿色版与 NSIS 安装包三种发行形式，NativeAOT 免装 .NET

## 适用场景

- 离线批量放大动漫或照片图片并降噪
- 多引擎多倍率试验不同超分模型效果
- 在无网络环境下本地处理图片增强

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3: 在本地完成图片放大、降噪与细节增强的桌面工具。基于 Avalonia 和 NCNN-Vulkan，提供 Waifu2x、Real-ESRGAN、SRMD 三种引擎，图片处理无需联网。
> L21: - **三种增强引擎**：切换 Waifu2x、Real-ESRGAN、SRMD，并选择对应模型、倍率和降噪参数。

## 星数曲线

```mermaid
xychart-beta
    title "X-Lucifer/X.SuperResolution 星数(近 15 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 40 --> 128
    line [50, 47, 57, 58, 59, 60, 61, 62, 64, 65, 77, 96, 107, 119, 121]
```

2026-11-02 50 → 2026-12-05 121（+71）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `b72b8e399e5f` · [字段定义](../../DATASET.md)*
