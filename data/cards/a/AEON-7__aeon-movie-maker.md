# AEON-7/aeon-movie-maker

⭐ 15 · Python · MIT · 推送 2026-11-13 · [GitHub](https://github.com/AEON-7/aeon-movie-maker) · 个人维护

**面向创作者的 LTX 2.3 文本/图片生成电影级视频 CLI**

基于 LTX 2.3 22B（distilled fp8）视频模型的 Python CLI，通过 HTTP 向 ComfyUI 发送工作流指令生成视频。提供三个子命令：clip 渲染单镜头、screenplay 按结构化 JSON 渲染多镜头影片（末帧承接保持角色/场景连续性）、stitch 将对白+音乐+音效以侧链闪避混音成片。支持 T2V/I2V、Prompt Relay 单次前向联合生成音视频与口型同步、按角色的种子偏移与按场景 LoRA 路由。依赖外部 ComfyUI 服务、ffmpeg，约 80 GB 磁盘存放模型检查点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三个子命令：clip / screenplay / stitch 覆盖单镜头到成片混音
- 末帧承接与按角色种子偏移实现跨镜头角色一致性
- Prompt Relay 流程单次前向联合生成视频+对白+口型同步
- stitch 阶段侧链闪避混音（音乐在人声下压 ~12 dB）

## 适用场景

- 从文本提示渲染单个电影感视频片段
- 用结构化剧本 JSON 生成角色连贯的多镜头短片
- 把渲染片段与对白、配乐、音效合成为成片
- 为 AI agent 提供可复制的视频生产 runbook（AGENTS.md）

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L4: > Fast cinematic video generation built around LTX 2.3 22B (distilled fp8). Three subcommands: render a single clip,
> L32: |**ComfyUI**|The model-serving program that actually generates the pixels. This tool sends it workflow instructions
> L222: - Python 3.10+, ffmpeg + ffprobe

## 星数曲线

```mermaid
xychart-beta
    title "AEON-7/aeon-movie-maker 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-21", "2027-01-02"]
    y-axis "stars" 13 --> 16
    line [14, 15, 15]
```

2026-12-03 14 → 2027-01-02 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `12ee3c622fb0` · [字段定义](../../DATASET.md)*
