# NSK-394/ai-video-agent

⭐ 10 · Python · MIT · 推送 2026-05-15 · [GitHub](https://github.com/NSK-394/ai-video-agent) · 个人维护

**分析参考视频剪辑风格并在 DaVinci Resolve 中自动重建剪辑的系统**

模块化 Python 流水线：输入参考视频，用 PySceneDetect/OpenCV 检测剪切点、librosa 追踪节拍、Whisper 转录语音，生成记录剪辑风格的 blueprint.json；再对用户素材做语义画像与打分排序，通过 DaVinci Resolve Python API 自动装配时间线，施加变速、缩放与转场特效，并输出字幕与质量评分报告。需 DaVinci Resolve Studio（免费版无 Python API），当前仅默认支持 Windows 外部脚本路径，Whisper 在 CPU 上运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 剪切检测+节拍追踪+语音转录生成结构化 blueprint JSON
- 素材语义画像（运动/景别/色调/能量）与多样性惩罚排序
- 5 个特效模块与 subtle/cinematic/aggressive/anime/gaming 预设
- 六因子质量评分输出 quality_report.json

## 适用场景

- 把喜欢的短视频剪辑风格套用到自己的素材上
- 为音乐视频生成节拍对齐的自动剪辑
- 批量产出带字幕和特效的时间线草稿再人工微调

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L12: AI Video Agent is a modular Python pipeline that bridges computer vision, audio analysis, and professional NLE soft
> L37: - **Speech transcription** — OpenAI Whisper with word-level timestamps → `captions.srt`

## 星数曲线

```mermaid
xychart-beta
    title "NSK-394/ai-video-agent 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-10 10 → 2026-12-12 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `52e0790b5892` · [字段定义](../../DATASET.md)*
