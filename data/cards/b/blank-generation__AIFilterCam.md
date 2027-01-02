# blank-generation/AIFilterCam

⭐ 4 · C++ · MIT · 推送 2026-12-28 · [GitHub](https://github.com/blank-generation/AIFilterCam) · 个人维护

**给 VJ 的本地提示词驱动实时 AI 视频滤镜**

面向 VJ 与现场视觉演出的 macOS 应用：读取摄像头或任意 Syphon 源，用 SD-Turbo（Core ML 本地推理）按文本提示词重绘画面，再发布为新的 Syphon 源供下游软件使用。针对直播场景做了处理：用光流追踪使 AI 帧跟随实时视频运动、帧行进中 UI 与输出不中断、支持提示词/强度/过渡等参数实时调节；换入 TAESD 编解码器将帧耗时从 488ms 降到 37ms。限制：AI 帧率约每秒 5 帧（M4 Pro 实测），仅支持 Apple Silicon Mac，需 macOS 13.1+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- SD-Turbo Core ML 本地推理，设置后无需联网与 API key
- 光流驱动的 live motion，在 AI 帧间隙让画面跟随实时视频
- TAESD 编解码器替换，单帧耗时 488ms→37ms
- Syphon 输入/输出，可插入现有 VJ 工作流链路

## 适用场景

- VJ 演出中给摄像头或 Syphon 信号加 AI 风格化滤镜
- 投影与流媒体直播中实时重绘画面
- 作为现有视觉软件链中的一个环节接入

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L5: AIFilterCam takes a webcam or any Syphon source, repaints
> L20: - **Local:** inference runs through Core ML. After setup it needs no internet
> L93: Syphon or webcam in -> 640x384 frame -> SD-Turbo (Core ML) -> temporal blend -> live motion -> transition -> Syphon

## 星数曲线

```mermaid
xychart-beta
    title "blank-generation/AIFilterCam 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-30 4 → 2027-01-02 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `32ef08bde4da` · [字段定义](../../DATASET.md)*
