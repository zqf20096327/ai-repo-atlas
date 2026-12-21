# AmarA032/Amara-Suite

⭐ 4 · JavaScript · GPL-3.0 · 推送 2026-12-13 · [GitHub](https://github.com/AmarA032/Amara-Suite) · [官网](https://amara032.itch.io/amara-suite) · 个人维护 · 中文 README

**面向创作者的离线桌面媒体与 AI 工具集（27 个工具）**

基于 PySide6 的桌面应用，集成 27 个媒体处理工具：视频下载（yt-dlp）、编码转换、压缩、剪辑时间线、GIF 制作、AI 超分（Real-ESRGAN/ONNX Runtime）、帧插值（RIFE）、离线字幕（whisper.cpp）、人声分离（MDX-Net）、背景移除（RVM/BiRefNet 等）及若干实用小工具。全部本地运行，无账号与遥测，Windows/Linux 提供安装包，源码运行需 Python 3.11+ 与 FFmpeg。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 27 个工具集中于单一 PySide6 桌面应用，Windows/Linux 本地运行
- AI 模型按需下载并做 SHA-256 校验，支持 HTTP Range 部分提取
- Real-ESRGAN 权重经自定义安全 unpickler 编译为 ONNX 图，无需 PyTorch 依赖
- 支持 10 种语言即时切换与 Ed25519 签名校验的自动更新

## 适用场景

- 下载、转换、压缩视频并内嵌字幕
- 照片和视频的超分辨率放大与背景移除
- 歌曲人声/伴奏分离与音频响度归一化
- 横屏视频转换为 Shorts/Reels 竖屏格式

## 场景标签

`语音识别` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L23: **Amara Suite 3.0** brings **27 tools** together in a single, carefully crafted PySide6 desktop app that runs **100
> L51: |**Background Remover (AI)**|Remove or replace backgrounds in **photos and videos** using **Robust Video Matting (R
> L57: * **Utilities:** Auto Clicker (human-like timing & global hotkey), Pomodoro Timer, Safe Scientific Calculator, Goog

## 星数曲线

```mermaid
xychart-beta
    title "AmarA032/Amara-Suite 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-21"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-05 4 → 2026-12-21 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `58c159148adc` · [字段定义](../../DATASET.md)*
