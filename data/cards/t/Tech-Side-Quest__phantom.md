# Tech-Side-Quest/phantom

⭐ 27 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/Tech-Side-Quest/phantom) · 个人维护

**本地音视频系统：从多人重叠对话中分离所选说话人的声音**

PHANTOM 是一个实验性的本地音频-视觉目标说话人提取系统：输入多人同时说话的视频，检测每个人脸、追踪唇部动作，用唇动特征驱动 Falcon 模型把对应人声从混音中分离，每人一个独立通道，可在仪表盘中调节音量、静音、独奏并导出 WAV/MP4。提供离线处理（Video Lab）与实时模式（Live Studio，约 1.1–1.3 秒缓冲延迟），全部在本地运行、监听 127.0.0.1。EP.006 增加手势选择与 ECHO 桌面代理联动（仅限 Apple Silicon Mac）。项目自述为实验状态，Windows/Linux 上 NVIDIA GPU 路径未经验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 点击人脸即可提取该说话人声音，每脸一个独立音频通道
- 模型栈含 Falcon（提取）、YuNet（人脸检测）、MediaPipe（唇部关键点）、WeSpeaker（声纹校验）
- 支持实时与离线两种模式，及 SI-SDR 基准评测与频谱可视化
- 全部本地运行，无云端、无账号、无遥测

## 适用场景

- 从多人同时说话的录像中单独听清某一个人的声音
- 为每个说话人生成独立音轨用于后期剪辑或分析
- 在本地以手势或点击控制提取目标说话人

## 场景标签

`多模态` · 领域:感知与多模态

## 证据(README 行号)

> L7: PROJECT PHANTOM is an experimental, local **audio-visual target-speaker extraction** system. Give it a
> L13: fed to the Falcon audio-visual model) and audio processing (chunked extraction, voiceprints, mixing).
> L14: Everything runs on your own machine: no cloud, no accounts, no telemetry.

## 星数曲线

```mermaid
xychart-beta
    title "Tech-Side-Quest/phantom 星数(近 7 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 16 --> 28
    line [17, 20, 23, 25, 26, 27, 27]
```

2026-12-25 17 → 2027-01-02 27（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `e1c29d61b2a0` · [字段定义](../../DATASET.md)*
