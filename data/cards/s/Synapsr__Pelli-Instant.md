# Synapsr/Pelli-Instant

⭐ 38 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Synapsr/Pelli-Instant) · [官网](https://instant.pelli.io) · 组织维护

**给摄影师的本地 AI 选片工具：自动筛糊片闭眼并导出 Lightroom 评分**

面向 Mac 与 Windows 摄影师的本地照片选片桌面应用：拖入 RAW/JPEG 文件夹后自动标记失焦、运动模糊、闭眼、曝光偏差与重复/连拍照片，将照片分为 Selected、To review、Rejected 三组；用户可键盘复核改判，导出星标与色标到 Lightroom/Capture One/Bridge 的 .xmp，或复制选片、归档废片。AI 模型经 ONNX Runtime 在本机运行（Apple Silicon 用 CPU、Windows 用 DirectML），离线可用、无需账号。基础功能免费；Plus 一次性付费提供最大精度、AI 搜索与 AI 顾问等。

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

- 本地 ONNX Runtime 推理：检测模糊、运动模糊、闭眼、曝光与重复，不上传照片、可离线
- RAW 格式覆盖 Canon/Nikon/Sony/Fujifilm 等多品牌，读取机内嵌预览而不解码 RAW
- 导出星标/色标/Pick 标志到 .xmp，兼容 Lightroom、Capture One、Bridge、darktable
- 连拍分组保留最佳一张，三档灵敏度即时重排

## 适用场景

- 婚礼或活动拍摄后快速筛掉糊片、闭眼与重复照片
- 选片结果直接写入 Lightroom 的星标与色标工作流
- 客户交付前按文件夹整理 RAW 与 JPEG 混合素材

## 场景标签

`目标检测` `图像视频处理` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: **Free AI photo culling for Mac and Windows. Unlimited, no account, 100 % on your computer.**
> L28: - **100 % local.** The AI models run on your computer with ONNX Runtime, on the processor of Apple Silicon Macs (th

## 星数曲线

```mermaid
xychart-beta
    title "Synapsr/Pelli-Instant 星数(近 21 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 8 --> 40
    line [10, 11, 14, 15, 18, 19, 20, 21, 22, 24, 25, 27, 28, 29, 30, 31, 32, 33, 36, 38, 38]
```

2026-11-26 10 → 2026-12-25 38（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `dfae0022b3a0` · [字段定义](../../DATASET.md)*
