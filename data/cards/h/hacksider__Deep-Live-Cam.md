# hacksider/Deep-Live-Cam

⭐ 103,695 · Python · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/hacksider/Deep-Live-Cam) · [官网](https://deeplivecam.net/) · 个人维护

**单张图片实现实时换脸与一键视频 deepfake 的桌面工具**

基于 Python 的实时换脸工具：用户选择一张源人脸图片后，可对图像/视频执行换脸导出，或在 Webcam 模式下通过 OBS 等工具实时直播换脸。功能包括额头/嘴部遮罩保留原始表情、多人 Face Mapping 同时使用不同人脸。运行依赖 Python、pip、git、ffmpeg，需手动下载 gfpgan 与 inswagger ONNX 模型（约 300MB）；可选 CUDA、CoreML、DirectML、OpenVINO 执行提供者加速。内置内容检查阻止处理不当媒体，另有付费 Ultimate 预编译版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 8.1 天,年发版 9,82 位贡献者
- 涨星:近 1 天 **+13**(自 20261016 起算)
- 安装:pypi 包 `torch` 月下载 58,964,343
- 平台:WINDOWS · 协议:—

## 能力要点

- 单张图片即可实时换脸与视频 deepfake
- 支持 CUDA/CoreML/DirectML/OpenVINO 四种 GPU 加速执行提供者
- Face Mapping 支持多主体同时使用不同人脸
- 内置内容检查阻止处理裸露、血腥等不当媒体

## 适用场景

- 为视频内容替换人脸并导出成片
- 直播时用 OBS 搭配实现实时换脸
- 为动画角色设计制作换装/换脸素材

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L3:  Real-time face swap and video deepfake with a single click and only a single image.
> L186: **Run:** If you don't have a GPU, you can run Deep-Live-Cam using `python run.py`. Note that initial execution wil
> L323: - Click "Live".

## 星数曲线

```mermaid
xychart-beta
    title "hacksider/Deep-Live-Cam 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 98814 --> 104114
    line [99255, 99286, 99312, 99335, 99351, 99411, 99431, 99458, 99491, 99517, 99555, 99573, 99623, 99650, 99663, 99752, 100088, 100548, 101416, 101812, 102298, 102414, 102624, 103214, 103523, 103673, 103673]
```

2026-12-04 99,255 → 2027-01-02 103,673（+4,418）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `0d647e51d550` · [字段定义](../../DATASET.md)*
