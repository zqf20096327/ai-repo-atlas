# monteslu/loukai

⭐ 50 · JavaScript · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/monteslu/loukai) · 个人维护

**本地运行的卡拉OK软件：用 AI 分离音轨并转录歌词创建卡拉OK文件**

基于 Electron 的桌面卡拉OK软件，本地运行，播放和创建基于 M4A Stems（NI Stems 标准）的卡拉OK文件。内置 Creator 处理本地音频：用 Demucs 做人声/伴奏分离、Whisper 转录歌词、CREPE 检测调性，打包为 .stem.mp4。播放支持逐轨音量控制、双输出路由、实时修音、游戏手柄操作、Web 管理端远程点歌。跨平台打包为 AppImage/Flatpak/NSIS/DMG。许可证为 AGPL-3.0。限制：歌曲创建需要支持 WebGPU 的 GPU，无 CPU 回退。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Creator 流程：Demucs 分离音轨 + Whisper 转录歌词 + CREPE 检测调性，输出 .stem.mp4
- 基于 NI Stems 开放格式，兼容 Traktor、Mixxx 等 DJ 软件
- 逐轨实时控制、PA/IEM 双输出路由与实时 Auto-Tune 修音
- Web 管理端支持远程点歌、审批与 Socket.IO 多设备同步

## 适用场景

- 用自己的音乐本地创建和播放卡拉OK曲库
- 现场演出时给歌手监听轨与人声修音
- 通过网络让宾客扫码点歌并管理队列

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L14: Loukai is a free, open source karaoke software that runs locally on your computer to **play** and **create** karaok
> L26: - **Create Your Own**: Built-in Creator processes your audio files into stem-separated karaoke with AI-transcribed 
> L264:  - Separate audio into stems using Demucs (AI stem separation)

## 星数曲线

```mermaid
xychart-beta
    title "monteslu/loukai 星数(近 7 点)"
    x-axis ["2026-11-26", "2026-11-30", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-24", "2026-12-25"]
    y-axis "stars" 44 --> 51
    line [45, 46, 47, 48, 49, 50, 50]
```

2026-11-26 45 → 2026-12-25 50（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `216abc721f2e` · [字段定义](../../DATASET.md)*
