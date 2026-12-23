# g4lb/camera-recorder-with-human-detection

⭐ 17 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/g4lb/camera-recorder-with-human-detection) · [官网](https://ga1.medium.com/building-a-camera-recorder-with-human-detection-using-python-and-opencv-9c5baefba269) · 个人维护

**本地视频/摄像头人体检测剪辑工具：只保留有人片段**

命令行工具：输入视频文件或摄像头录像，用 YOLOX-tiny 检测人体，仅用 ffmpeg 复制含人物的片段（不重新编码，画质不变），片段文件名含起始时间。可调参数包括输出目录、前后保留秒数、每秒采样帧数与置信度阈值。首次运行下载 20 MB 检测模型，ffmpeg 随包内置。另有 camera_recorder.py 脚本录制摄像头画面。局限性：人物出现不足半秒可能漏检，片段起始点对齐关键帧可能略提前。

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

- YOLOX-tiny（Apache-2.0）人体检测，跳过未变化帧加速处理
- ffmpeg 流复制剪辑，无重新编码、画质不变
- 支持单视频文件或整个录像目录批量处理
- 摄像头录制脚本 camera_recorder.py 按 q 键结束

## 适用场景

- 把监控录像/长视频只剪出有人出现的片段
- 录制摄像头画面并自动筛出有人片段
- 本地离线处理，不想上传视频到服务器

## 场景标签

`目标检测` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3: Give it a video, get only the clips with people. It runs on your computer, with no server and no account.
> L34: 2. It looks for people with YOLOX-tiny (Apache-2.0).

## 星数曲线

```mermaid
xychart-beta
    title "g4lb/camera-recorder-with-human-detection 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-23"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-12-21 17 → 2026-12-23 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `f7d828fe4154` · [字段定义](../../DATASET.md)*
