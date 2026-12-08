# B3D-Makers/openfang-auto-clip

⭐ 120 · HTML · 推送 2026-12-06 · [GitHub](https://github.com/B3D-Makers/openfang-auto-clip) · 个人维护

**面向内容创作者的本地视频自动切片与竖版剪辑工具**

以阶段化流水线处理原始素材：拉取媒体到本地、时间锚定的语音转录、基于转录与视觉线索生成可编辑的镜头计划、竖版重构与色彩/速度/特效叠加、字幕烧录与语音合成、输出到带评审报告的时间戳目录。底层为 Python 与 FFmpeg，各阶段可替换扩展；提供命令行与本地 Web 控制台两种驱动方式。默认本地 Whisper 转录与 Edge TTS，可选接入云端供应商；无账号、无上传，素材与 API key 留在本机。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 转录锚定的镜头计划：每个候选片段含出入点、置信度与理由，可在渲染前编辑
- 本地优先：默认本地 Whisper 转录与 Edge TTS 语音，可完全离线运行
- 线性可检查的六阶段流水线，每阶段产出可读取的工件（时间戳目录、元数据、缩略图、评审报告）
- 命令行与本地 Web 控制台双入口，任务历史与配置可复用为模板

## 适用场景

- 把长视频自动切成 9:16 竖版短视频并生成字幕
- 为 TikTok/Reels/Shorts 等平台批量产出预设尺寸的剪辑
- 在离线或隐私敏感环境下本地处理素材
- 以可编辑的镜头计划替代逐帧手工剪辑

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L42: **2. Listen.** Speech gets transcribed time-anchored text, so the understands not just what was said but exactly wh
> L146: A: Yes — the entire runs on your own hardware with no subscription tier, no per-render metering, and no account ga

## 星数曲线

```mermaid
xychart-beta
    title "B3D-Makers/openfang-auto-clip 星数(近 3 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-08"]
    y-axis "stars" 36 --> 127
    line [43, 120, 120]
```

2026-12-05 43 → 2026-12-08 120（+77）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `707243d86fee` · [字段定义](../../DATASET.md)*
