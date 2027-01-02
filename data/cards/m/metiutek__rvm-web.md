# metiutek/rvm-web

⭐ 10 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/metiutek/rvm-web) · [官网](https://metiu.xyz) · 个人维护

**本地运行的无绿幕视频背景移除与图像视频编辑工具**

通过 uv 一键安装的本地 Web 应用（localhost:7860），在用户自己的机器上运行，视频不上传。核心功能是基于 RobustVideoMatting（MobileNetV3/ResNet50）的视频背景移除，导出带真实 alpha 通道的 MP4、遮罩或 PNG 序列，可直接导入剪辑软件；另含 rembg 图像抠图、Lanczos/Real-ESRGAN 升采样、Pillow 图像编辑、ffmpeg 视频编辑和 Demucs 人声分离。CUDA 加速可选，无 GPU 自动回退 CPU。MIT 许可，模型权重首次使用时自动下载，之后可完全离线。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- RobustVideoMatting 视频背景移除，导出真实 RGBA 透明视频/PNG 序列
- Real-ESRGAN 内置升采样，2×/4×，视频升采样保留原音轨
- Demucs 人声/伴奏分离，支持 4 轨道输出
- 本地运行，模型下载后完全离线，CUDA 可选并自动回退 CPU

## 适用场景

- 无绿幕条件下抠出视频人物用于剪辑合成
- 素材涉及客户机密或隐私不愿上传在线工具
- 离线批量放大模糊视频至 2×/4×
- 从歌曲中分离人声与伴奏

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L62: - **Video background removal** (RobustVideoMatting) — MobileNetV3 (fast) or ResNet50 (accurate); export as MP4 comp
> L72: - GPU accelerated (CUDA) with automatic CPU fallback
> L173: No. RVM runs a local web UI on `localhost`; files never leave your computer. After the

## 星数曲线

```mermaid
xychart-beta
    title "metiutek/rvm-web 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2027-01-01 10 → 2027-01-02 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `885b4c93e6e8` · [字段定义](../../DATASET.md)*
