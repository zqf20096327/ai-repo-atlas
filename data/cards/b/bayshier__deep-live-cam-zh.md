# bayshier/deep-live-cam-zh

⭐ 4 · Python · AGPL-3.0 · 推送 2026-11-23 · [GitHub](https://github.com/bayshier/deep-live-cam-zh) · 个人维护 · 中文 README

**Deep-Live-Cam 中文版：一张照片实现实时换脸/视频 deepfake**

汉化自 hacksider/Deep-Live-Cam 的实时换脸工具，附免责声明译文与合规提示。功能包括单张图片驱动的摄像头实时换脸、图片/视频模式换脸、Mouth Mask 保留原嘴部动作、多人脸映射，可配合 OBS 推流使用。内置内容检查以阻止处理不当媒体。手动安装需 Python 3.11-3.14、git、ffmpeg，运行需下载约 300MB 模型；支持 CUDA/CoreML/DirectML/OpenVINO 多种执行后端；另有官网提供的预构建版本（Ultimate 含付费专属功能）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单张照片驱动摄像头实时换脸，配合 OBS 推流使用
- Mouth Mask 保留原嘴部动作与多人脸同时映射
- 支持 CUDA/CoreML/DirectML/OpenVINO 执行后端
- 内置不当媒体检查与深度伪造使用合规提示

## 适用场景

- 用一张照片在视频通话/直播中实时换脸
- 为图片和视频替换人脸生成内容
- 直播节目或短视频创作中的实时人脸表演

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L5:  Real-time face swap and video deepfake with a single click and only a single image.
> L105: ## Installation (Manual)
> L175: **Run:** If you don't have a GPU, you can run Deep-Live-Cam using `python run.py`. Note that initial execution wil

## 星数曲线

```mermaid
xychart-beta
    title "bayshier/deep-live-cam-zh 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-14 3 → 2027-01-01 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `037543c57d3a` · [字段定义](../../DATASET.md)*
