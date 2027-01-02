# zzzaib/ondago-editor

⭐ 13 · Python · MIT · 推送 2026-11-21 · [GitHub](https://github.com/zzzaib/ondago-editor) · [官网](www.zaan.tech) · 个人维护

**本地离线 AI 视频剪辑器：原始录像一键产出成片与 Reel**

面向 Windows 与 macOS 的桌面应用，将原始录像自动剪辑为 YouTube 16:9 视频与 9:16 Instagram Reel：删除静音、口头填充词与重复段落，逐词动画字幕（含印地英语 Hinglish 模型）、B-roll、涂鸦动效、缩放、音效、缩略图与元数据，并可一键上传。所有 AI 推理在本机 GPU 上运行（Windows 需 NVIDIA，Mac 用 Apple Silicon），v2 起支持手机端远程操控剪辑。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地推理完成剪辑、字幕、B-roll 筛选与 AI 图像生成（SigLIP/Qwen VL/FLUX）
- Hinglish 专用语音模型生成罗马字母字幕
- 支持从 3 小时长视频/直播流中按评分截取最佳片段
- 手机浏览器远程操控剪辑，经 Tailscale 或 Cloudflare 链接免公网 IP

## 适用场景

- 把原始录像一键剪成 YouTube 视频和 Instagram Reel
- 从直播回放或长视频中批量截取适合发 Reel 的片段
- 无网络或不愿上传素材的环境下离线剪辑

## 场景标签

`图像生成` `语音识别` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L3: **Offline AI video editor for YouTube & Instagram Reels. Raw recording in, finished edit out, on your own GPU.**
> L5: OnDaGo Editor is a one-click desktop app for **Windows and macOS** (Apple Silicon M1/M2/M3/M4 and Intel Macs). It cu
> L120: - **GPU:** NVIDIA with **8 GB VRAM** recommended (6 GB works, see above), driver **560 or newer**

## 星数曲线

```mermaid
xychart-beta
    title "zzzaib/ondago-editor 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-20", "2027-01-02"]
    y-axis "stars" 10 --> 14
    line [11, 12, 13, 13]
```

2026-12-04 11 → 2027-01-02 13（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `05947ab90328` · [字段定义](../../DATASET.md)*
