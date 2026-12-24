# ALPERDURUKAN/LiveFacer

⭐ 23 · Python · 推送 2026-10-31 · [GitHub](https://github.com/ALPERDURUKAN/LiveFacer) · [官网](https://durq.gumroad.com/l/livefacer) · 个人维护

**给主播/创作者的 Windows 实时人脸交换应用，离线运行**

基于 Python 与 CustomTkinter 的实时人脸交换桌面应用：对摄像头画面、视频与照片进行换脸，保留眼睛、眉毛与嘴部的自然表情（Eyes/Eyebrows/Mouth Mask），内置 GFPGAN 并可选 GPEN-512/256 增强器，可从应用内启动 Virtual Camera 输出到 OBS 等软件。官方渠道是付费订阅的便携版 Windows 安装包（约 4 GB 下载、10 GB 解压空间），随附运行时与模型；仓库同时提供源码构建路径，需自行配置 Python 环境、依赖、模型与 GPU 驱动。README 要求使用他人肖像需获许可并披露 AI 生成内容。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实时摄像头换脸，30 FPS，虚拟相机输出到 OBS/视频通话应用
- Eyes/Eyebrows/12 点 Mouth Mask 保留自然表情
- 内置 GFPGAN 增强，可选 GPEN-512/256，强度可调
- 提供 NVIDIA/AMD/Intel/CPU 四种启动器，核心功能 100% 离线

## 适用场景

- 直播或视频通话中实时换脸并通过虚拟相机推流
- 为视频素材做批量人脸替换并 GPU 加速导出
- 多人视频中对不同人物分别指定来源面孔（Many Faces/Map Faces）

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L3: # LiveFacer | Real-Time AI Face Swap for Windows, Webcam, OBS & Video
> L9: Keep your **natural eye movements, blinks and facial expressions** while you swap faces on a live webcam, stream thr
> L41: |**Live webcam face swap**|Live preview, FPS overlay, mirror mode, adjustable resolution and facial masks|

## 星数曲线

```mermaid
xychart-beta
    title "ALPERDURUKAN/LiveFacer 星数(近 8 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-02", "2026-12-04", "2026-12-15", "2026-12-18", "2026-12-22", "2026-12-24"]
    y-axis "stars" 21 --> 27
    line [26, 24, 23, 24, 23, 22, 23, 23]
```

2026-11-25 26 → 2026-12-24 23（-3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `a649d192a8c3` · [字段定义](../../DATASET.md)*
