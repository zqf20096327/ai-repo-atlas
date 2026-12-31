# huchukato/stemify-audio-splitter

⭐ 26 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/huchukato/stemify-audio-splitter) · [官网](https://huchukato.dev/) · 个人维护

**用 Demucs v4 将歌曲拆分成人声/鼓/贝斯等音轨**

基于 Facebook Research Demucs v4 (htdemucs) 的音频分轨工具，将歌曲拆分为人声、鼓、贝斯、伴奏四条音轨，并自动检测 BPM 与调性写入文件名。提供两种形态：打包 Python 后端的 Electron 桌面应用（macOS/Windows/Linux 安装包），或自托管 Web 应用（React 19 前端 + Flask 后端）。附带内置曲库回放历史分轨、波形点击定位播放器、ZIP 一键下载，以及通过 AbletonMCP 服务器让 AI 助手控制 Ableton Live 加载音轨的集成路径。上传文件限制 20 MB。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Demucs v4 (htdemucs) 四轨分离，文件名自动嵌入 BPM 与调性（librosa 分析）
- 桌面应用内置 PyInstaller 打包的 Python 后端，模型约 84 MB 首次使用时自动下载
- Apple Silicon 上支持 Metal (MPS) GPU 加速，不可用时回退 CPU
- AbletonMCP 集成：AI 助手（Claude Desktop 等）可将分轨载入 Ableton Live

## 适用场景

- 把一首歌拆出人声和伴奏用于翻唱或采样
- 从上传的 MP3 中批量分离鼓、贝斯等乐器音轨
- 让 AI 助手把分离出的音轨载入 Ableton 进行编曲

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L12: Split any song into **vocals, drums, bass and instrumental** with AI — available as a **desktop app** (macOS, Windo
> L17: - 🎚️ **AI stem separation** — Facebook Research Demucs v4 (htdemucs)
> L85: 1. Drop an MP3 (up to 20 MB) into the app

## 星数曲线

```mermaid
xychart-beta
    title "huchukato/stemify-audio-splitter 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-05", "2026-12-12", "2026-12-22", "2026-12-31"]
    y-axis "stars" 21 --> 27
    line [22, 23, 25, 26, 26]
```

2026-12-02 22 → 2026-12-31 26（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `c6385fe578a5` · [字段定义](../../DATASET.md)*
