# Tech-Side-Quest/phantom

⭐ 23 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/Tech-Side-Quest/phantom) · 个人维护

**本地音视频目标说话人提取系统：按人脸分离重叠语音**

PHANTOM 是一个实验性的本地音频-视觉目标说话人提取系统：输入多人同时说话的视频，检测每张人脸、读取唇动，用 Falcon 音视频模型把对应人的语音从混合音频中分离出来，每人一条音轨，提供推子、静音、独奏等混音操作，可导出 WAV/MP4。离线模式整段处理（8 秒分块），Live Studio 用摄像头和麦克风实时提取，延迟约 1.1–1.3 秒。全部本地运行，仅绑定 127.0.0.1。当前为实验性 v0.1.0，仅在 Apple Silicon Mac 上实测过。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 点击视频中人脸即可独听该说话人的声音
- 模型栈含 Falcon（11.7M 参数）+ YuNet 人脸检测 + MediaPipe 唇部关键点，核心权重共 51.1 MB
- 离线混音为纯 DSP，浏览器内推子即时响应；每轨可导出 WAV
- Benchmark Arena 提供 15 个合成场景的 SI-SDR 泄漏评测

## 适用场景

- 从多人重叠对话的视频中分离并单独收听某个说话人
- 为视频制作各说话人的独立音轨用于后期混音
- 在本地跑基准测试比较语音分离质量（SI-SDR、泄漏）

## 场景标签

`人脸识别` `多模态` · 领域:感知与多模态

## 证据(README 行号)

> L7: PROJECT PHANTOM is an experimental, local **audio-visual target-speaker extraction** system. Give it a
> L12: It combines computer vision (face detection, landmarks and tracking), visual speech features (mouth crops
> L14: Everything runs on your own machine: no cloud, no accounts, no telemetry.

## 星数曲线

```mermaid
xychart-beta
    title "Tech-Side-Quest/phantom 星数(近 3 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 16 --> 24
    line [17, 20, 23]
```

2026-12-25 17 → 2026-12-27 23（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `ffc32040d9ef` · [字段定义](../../DATASET.md)*
