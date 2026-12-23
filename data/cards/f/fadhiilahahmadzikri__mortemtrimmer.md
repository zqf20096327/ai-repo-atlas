# fadhiilahahmadzikri/mortemtrimmer

⭐ 19 · Python · MIT · 推送 2026-11-26 · [GitHub](https://github.com/fadhiilahahmadzikri/mortemtrimmer) · [官网](https://mortemtrimmer.pages.dev) · 个人维护

**Windows 离线工具：一键移除视频/音频静默段并降噪**

面向 Windows x64 的桌面与 CLI 媒体处理管线，自动检测并移除音视频中的静默停顿，可选背景噪声抑制，输出前用 PyAV 校验流完整性且不覆盖原文件。AI 机制：Silero VAD、Faster-Whisper 语义 VAD、能量门限三种语音检测引擎，DeepFilterNet3 与谱减法两种降噪模式。安装包自包含 FFmpeg、PyTorch CPU 与全部模型权重，装后零联网下载，支持资源管理器右键调用与托盘后台服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种语音检测引擎：Silero VAD（默认）、Faster-Whisper、能量门限
- 两种降噪模式：DeepFilterNet3 深度语音增强与谱减法
- 安装包 100% 自包含离线运行，零运行时下载
- Explorer 右键一键裁剪 + 托盘守护进程 + PyQt6 设置界面

## 适用场景

- 批量去除播客/视频录制中的死空气与长停顿
- 给录像去掉背景噪声并保留广播级音画同步
- 离线环境下处理敏感素材，不联网不上传

## 场景标签

 · 领域:音视频工具/内容创作

## 证据(README 行号)

> L30: **Mortem Trimmer** (**Mortem**) is a production-grade Windows desktop and CLI media pipeline that automatically det
> L44: |**4 Speech Detection Engines**|Silero Neural VAD (`silero`), Faster-Whisper Semantic VAD (`whisper`), Energy Level
> L82: - Pre-verified offline model weights (`packaging/offline_models`): Silero VAD `v6.2`, Faster-Whisper `tiny` & `base

## 星数曲线

```mermaid
xychart-beta
    title "fadhiilahahmadzikri/mortemtrimmer 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-11-27", "2026-12-15", "2026-12-22", "2026-12-23"]
    y-axis "stars" 15 --> 20
    line [16, 17, 18, 19, 19]
```

2026-11-24 16 → 2026-12-23 19（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `01ba44448be7` · [字段定义](../../DATASET.md)*
