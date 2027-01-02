# demondevx/RigSlate

⭐ 3 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/demondevx/RigSlate) · [官网](https://demondevx.github.io/RigSlate/) · 个人维护

**本地自托管 AI 视频与同步音频生成工作室**

开源自托管的 AI 视频合成与电影摄影工作室：React 前端暗房工作站配 FastAPI+SQLite 控制面，通过 loopback HTTP/WebSocket 编排独立 ComfyUI 推理运行时。支持 Wan 2.2 Dual-Expert MoE、LTX-2.3 两阶段原生音视频、24 个相机预设、5 种视觉风格、MMAudio 24fps 同步音频、FFmpeg 粗剪时间线导出，按 8-24GB+ VRAM 分四档自动探测配置。模型缓存后完全本地运行，无需 API key，MIT 许可，与 GPL-3.0 ComfyUI 进程隔离。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多引擎视频合成：Wan 2.2 Dual-Expert MoE 720p FP8 与 LTX-2.3 两阶段 HD 原生音视频
- 24 个内置相机预设（Wan Camera LoRA + 触发短语）与 5 种视觉风格模式
- MMAudio 24fps 帧同步音频与 FFmpeg 粗剪时间线（-18 LUFS 响度归一、交叉淡化）
- 4 档 GPU VRAM 自动探测（8-24GB+），57 个免门控开放权重模型带 SHA-256 校验

## 适用场景

- 在本地 GPU 上生成带同步音效的 AI 视频
- 通过相机预设控制镜头运动（推拉、环绕、吊臂等）
- 无 GPU 环境下用 mock 模式体验工作流与时间线功能
- 多镜头粗剪与批量渲染分镜序列

## 场景标签

`视频生成` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L15: **RigSlate** is an open-source, self-hosted, local-first AI video synthesis and cinematography studio (`MIT` licens
> L89:  - **Wan 2.2 Dual-Expert MoE (HighNoise + LowNoise):** Native `1280x720` FP8 on 16-24 GB+ GPUs and `832x480` GGUF Q
> L94: - **Universal 24 fps Synchronized Audio (MMAudio + LTX-2.3 Native AV):**

## 星数曲线

```mermaid
xychart-beta
    title "demondevx/RigSlate 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2027-01-01 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `885e213c890e` · [字段定义](../../DATASET.md)*
