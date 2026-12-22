# Synapsr/Pelli-Instant

⭐ 33 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/Synapsr/Pelli-Instant) · [官网](https://instant.pelli.io) · 组织维护

**面向摄影师的本地 AI 照片筛选工具，自动剔除模糊、闭眼与重复照片**

基于 Tauri 2 的 Mac/Windows 桌面应用，将拍摄文件夹拖入后自动按模糊、运动模糊、闭眼、曝光偏差、连拍与重复等标准分类为 Selected / To review / Rejected 三组。模型经 ONNX Runtime 在本地运行（Apple Silicon 用 CPU，Windows 用 DirectML），照片不上传、可离线工作。读取相机内嵌的 RAW 预览而非解码 RAW，支持主流相机格式。导出 .xmp 星级、色标与 Pick/Reject 标记供 Lightroom、Capture One、Bridge、darktable 使用；也可复制选片或移入废片子文件夹，不删除任何文件。MIT 许可，免费无账号；一次性付费的 Plus 增加更高精度模型、AI 搜索与详细统计。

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

- 本地 ONNX Runtime 推理（Apple Silicon CPU / Windows DirectML），离线可用
- 按模糊、闭眼、曝光、连拍去重等标准分三档，每项检查可单独开关
- 导出 .xmp 星级与色标至 Lightroom / Capture One / Bridge / darktable
- 支持 CR2/CR3、NEF、ARW、RAF、DNG 等 RAW 及 JPEG/PNG/TIFF

## 适用场景

- 婚礼或活动拍摄后快速筛选上千张照片
- 把选片结果与星级直接导入 Lightroom 工作流
- 连拍组中自动保留最佳一张并归档废片
- 无网络环境下离线整理照片

## 场景标签

 · 领域:摄影/桌面工具

## 证据(README 行号)

> L5: **Free AI photo culling for Mac and Windows. Unlimited, no account, 100 % on your computer.**
> L28: - **100 % local.** The AI models run on your computer with ONNX Runtime, on the processor of Apple Silicon Macs (th
> L38: 2. **Let it sort.** Before the first analysis, Pelli Instant shows what it will check; turn off what you don't want

## 星数曲线

```mermaid
xychart-beta
    title "Synapsr/Pelli-Instant 星数(近 19 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 7 --> 35
    line [9, 10, 11, 14, 15, 18, 19, 20, 21, 22, 24, 25, 27, 28, 29, 30, 31, 32, 33]
```

2026-11-23 9 → 2026-12-22 33（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `4ccca8225501` · [字段定义](../../DATASET.md)*
