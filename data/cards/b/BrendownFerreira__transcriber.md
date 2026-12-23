# BrendownFerreira/transcriber

⭐ 160 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/BrendownFerreira/transcriber) · 个人维护

**本地自托管音频/视频转录工具，用 Whisper 生成文本与字幕**

基于 FastAPI 的自托管 Web 应用：上传本地音视频文件或粘贴 YouTube 等链接（经 yt-dlp 下载），由 faster-whisper 在 CPU 或 GPU 上转录，输出带时间戳的文本，可导出 TXT、SRT、VTT、JSON。内置行级播放校对编辑器与字幕拆分/合并/重定时功能，本地库存储媒体与文本并支持搜索。提供 Windows 安装包、pipx/uvx 源码运行与 Docker 部署；无说话人标签、无登录鉴权，字幕不烧录进视频。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- faster-whisper 转录，支持 tiny 至 large-v3-turbo 六档模型与翻译为英文
- 行级播放校对，可整篇替换拼写并导出 SRT/VTT 字幕
- yt-dlp 链接导入与 REST API/WebSocket 任务接口
- 离线运行，模型缓存与 Hugging Face 共享目录

## 适用场景

- 把访谈、课程、会议录音转成文字稿
- 为视频生成 SRT/VTT 字幕并校对时间轴
- 通过 API 批量提交转录任务
- 在无网络环境离线转录本地文件

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L3: Turn audio, video and YouTube links into text with Whisper, on your own computer. Read it, copy it, correct it while
> L82: 1. The local server queues your file or downloads a single video with yt-dlp when its turn comes.
> L83: 2. One worker runs faster-whisper on your CPU or GPU and saves the media and timed transcript together.

## 星数曲线

```mermaid
xychart-beta
    title "BrendownFerreira/transcriber 星数(近 7 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-23"]
    y-axis "stars" 156 --> 161
    line [157, 158, 159, 160, 159, 160, 160]
```

2026-11-24 157 → 2026-12-23 160（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `9dbb6c957f27` · [字段定义](../../DATASET.md)*
