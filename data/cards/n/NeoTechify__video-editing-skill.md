# NeoTechify/video-editing-skill

⭐ 7 · Python · NOASSERTION · 推送 2026-12-10 · [GitHub](https://github.com/NeoTechify/video-editing-skill) · 组织维护

**让 AI 编码代理自动剪辑原始视频的技能包**

一个面向 AI 编码代理的技能仓库：提供工作流指令（SKILL.md）、剪辑知识文档、脚本、模板与音效，使 Claude Code、Codex、Cursor 等 coding agent 能将原始素材剪成成片。流程分 11 个阶段推进并逐段核验；粗剪基于 Whisper 词级时间戳去静音与口误，配 FFmpeg 音频处理、HyperFrames/Remotion 图形渲染、OpenCV 人脸定位，全部本地运行。支持 16:9 与 9:16 输出、从参考视频学习风格、自动 QC 与局部重渲染。需 Python 3.9+ 与一个代理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 11 阶段剪辑流程，逐段凭证据核验后才进入下一阶段
- 基于词级 Whisper 时间戳的粗剪、字幕与图形对位
- 从参考视频逐帧学习风格并存为可复用 profile，偏好文件本地保存
- 支持仅音频输入生成完整动态图形视频与竖版 9:16 导出

## 适用场景

- 把口播/播客原始录音剪成带字幕、图形与音效的成片
- 让代理按参考视频的风格批量产出横屏与竖屏版本
- 对成片指定时间点做局部修改并只重渲染该部分

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: A video editing skill for AI agents (skill name: `neotechify-video-editor`).
> L7: This repository is a **skill**: instructions, editing knowledge, scripts, templates and sound effects that turn
> L10: with FFmpeg, Whisper, HyperFrames and Remotion, all running locally on your machine.

## 星数曲线

```mermaid
xychart-beta
    title "NeoTechify/video-editing-skill 星数(近 5 点)"
    x-axis ["2026-12-10", "2026-12-23", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 8
    line [3, 4, 5, 7, 7]
```

2026-12-10 3 → 2027-01-01 7（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `af9ff8a27b05` · [字段定义](../../DATASET.md)*
