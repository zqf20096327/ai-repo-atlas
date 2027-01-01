# everworld-games/EverWorld-Omni

⭐ 50 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/everworld-games/EverWorld-Omni) · [官网](https://everworld.games/omni/) · 组织维护 · 中文 README

**33B 统一音视频生成模型：文本/关键帧/多模态参考生成 24fps 视频与立体声**

从 MiniMax-H3 微调的单个 33B transformer，支持四种生成模式：文生视频（T2VA）、图生视频（I2VA）、首尾帧连接（FL2VA）与多模态参考生成（REF2VA），可同时输出 24 fps 视频与同步 32 kHz 立体声。Compose2VA 允许在同一请求中组合关键帧与图像/视频/音频参考，包括首帧加独立语音参考。提供推理 SDK、CLI、Gradio Studio、ComfyUI 单文件权重与 4 个工作流；权重公开下载，Base 为 50 步采样，Turbo 为 6 步采样。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个 33B 模型统一四种生成模式，含零样本 Compose2VA 关键帧+参考组合
- 同步生成 32 kHz 立体声（对白、动作音、环境音）与 24 fps 视频
- 提供 6 步 Turbo 权重与 ComfyUI 单文件（bf16/fp8_scaled/int8_convrot）及 4 个工作流
- 提供权重校验脚本 verify_weights.py（配置、分片、SHA-256 校验）

## 适用场景

- 从文本或单张图片生成带同步声音的视频
- 用首帧加角色照片/语音参考生成人物出场镜头
- 在 ComfyUI 工作流中做首尾帧补全与音频口型生成

## 场景标签

`视频生成` `多模态` · 领域:内容生成

## 证据(README 行号)

> L41: **EverWorld-Omni-1.0** is our first step in scaling video generation toward an open, real-time interactive world mo
> L73: - **Four core modes, one model.** Start from text, animate a still, connect keyframes, or combine image, video and 

## 星数曲线

```mermaid
xychart-beta
    title "everworld-games/EverWorld-Omni 星数(近 6 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 9 --> 53
    line [12, 24, 25, 39, 47, 50]
```

2026-12-25 12 → 2027-01-01 50（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `e314449fdfee` · [字段定义](../../DATASET.md)*
