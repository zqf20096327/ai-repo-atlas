# AlexZorzi/MihonLift

⭐ 6 · Kotlin · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/AlexZorzi/MihonLift) · 个人维护

**为 Mihon 下载的漫画在手机端 AI 超分重写的 Android 应用**

独立 Android 应用，扫描 Mihon 及其分支（Komikku、TachiyomiSY 等）已下载的章节文件夹，用手机 GPU（Vulkan）或 NPU（Qualcomm AI Runtime、LiteRT/NeuroPilot 等）上运行的 Real-CUGAN、Real-ESRGAN、waifu2x 等模型超分漫画页面并原地写回，原文件备份后可一键还原；支持按漫画选模型、后台自动处理、引擎对比测试与实时预览。全程离线运行，不上传数据。需 Android 10+，NPU 需 arm64；非 Mihon 官方项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多模型可选：内置 Real-CUGAN SE，另有 Real-CUGAN Pro、Real-ESRGAN、SPAN、waifu2x、MangaJaNai 等可下载
- 支持 Snapdragon Hexagon、MediaTek NeuroPilot、Tensor、Exynos 的 NPU 运行，失败自动回退 GPU
- 原章节自动备份，可一键还原
- 引擎测试可对同一页面横向对比所有模型与处理器

## 适用场景

- 在手机上离线超分 Mihon 已下载的漫画章节
- 黑白漫画与彩色页分别指定不同模型
- 新下载章节后台自动超分

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L9: MihonLift upscales the chapters Mihon has downloaded, with AI models running on your phone's GPU or
> L31: - **Models**: Real-CUGAN SE is built in. Real-CUGAN Pro, Real-ESRGAN animevideov3, SPAN NomosUni,
> L85: 3. A model sharpens every page on the GPU or NPU. Nothing is uploaded.

## 星数曲线

```mermaid
xychart-beta
    title "AlexZorzi/MihonLift 星数(近 5 点)"
    x-axis ["2026-12-05", "2026-12-18", "2026-12-19", "2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 7
    line [3, 4, 5, 6, 6]
```

2026-12-05 3 → 2027-01-02 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `5638004f6989` · [字段定义](../../DATASET.md)*
