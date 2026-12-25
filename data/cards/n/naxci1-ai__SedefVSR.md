# naxci1-ai/SedefVSR

⭐ 3 · 推送 2026-12-14 · [GitHub](https://github.com/naxci1-ai/SedefVSR) · [官网](https://sedefvsr.nuhyurdu.com) · 个人维护

**Windows AI 视频超分工具：本地 NVIDIA GPU 4× 放大**

面向 Windows 用户的桌面视频超分应用：用 int8-convrot 扩散模型对低分辨率视频做 4× 放大，全程在本机 NVIDIA GPU 上运行，通过 NVENC 硬件编码导出 H.265/H.264/AV1。提供 Single/Split 逐帧对比、导出队列、暂停续渲、崩溃恢复断点、VRAM 自适应管理，并支持 PNG/JPEG 等静态图放大。安装包内置可断点续传的组件下载（运行时约 1970MB、模型约 4533MB）；专有许可，按账号登录，试用期后需订阅。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 扩散模型 4× 超分辨率，含时间一致性控制
- 本地 GPU 流水线（CUDA + NVENC），不上传素材
- 导出队列、暂停/恢复与崩溃安全断点续渲
- NVENC 导出 HEVC/H.264/AV1，另支持图片格式

## 适用场景

- 把老旧低分辨率视频放大到 4× 分辨率
- 批量排队导出多个超分任务
- 只渲染时间线上选定的片段范围

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L9: Turn old, soft or low-resolution footage into crisp **4× super-resolution** with a
> L30: |**Built for speed**|GPU-native pipeline (CUDA + NVENC encode) — no cloud upload, your footage never leaves your ma
> L87: Proprietary — all rights reserved. A **free trial** is provided per account;

## 星数曲线

```mermaid
xychart-beta
    title "naxci1-ai/SedefVSR 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `f8df8ae43150` · [字段定义](../../DATASET.md)*
