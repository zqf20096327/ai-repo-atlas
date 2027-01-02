# DeepLive-Cam/Deep-Live-Cam

⭐ 3 · Python · AGPL-3.0 · 推送 2026-11-17 · [GitHub](https://github.com/DeepLive-Cam/Deep-Live-Cam) · 个人维护

**单张图片实现摄像头直播与图片视频的实时换脸工具**

基于 ONNX 模型（gfpgan、inswapper）的面部替换桌面工具：读取一张参考人脸图像，应用到摄像头实时预览、图片或录制视频上，支持多脸同时映射、嘴部遮罩保留原始口型。提供图形界面与（标注为未维护的）CLI 参数，输出保存至目标文件同名目录。内置内容检查以阻止处理不适当媒体。手动安装需 Python、git、ffmpeg、Visual Studio 运行库，首次运行下载约 300MB 模型；另提供 Windows/Mac 预编译包及含 30+ 独占功能的 Ultimate 付费版。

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

## 能力要点

- 单张图片驱动的实时换脸（摄像头/图片/视频三种模式）
- Mouth Mask 保留原始口型与多主体面部映射
- 支持 CUDA/CoreML/DirectML/OpenVINO 多种执行提供程序
- 提供 Windows/Mac Silicon/CPU 等预编译安装包

## 适用场景

- 直播或视频通话中实时替换面部
- 为图片和视频批量应用参考人脸
- 实时演示、表演或制作梗图内容

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3:  Real-time face swap and video deepfake with a single click and only a single image.
> L288: - Execute `python run.py`.

## 星数曲线

```mermaid
xychart-beta
    title "DeepLive-Cam/Deep-Live-Cam 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-31 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `e58c5e84fdea` · [字段定义](../../DATASET.md)*
