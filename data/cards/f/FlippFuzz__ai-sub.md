# FlippFuzz/ai-sub

⭐ 15 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/FlippFuzz/ai-sub) · 个人维护

**为视频自动生成带翻译的英文字幕的 CLI 工具**

基于 Python 的命令行工具，调用 Google Gemini 对视频进行转录并翻译，生成时间轴同步的双语英文字幕。工作流将视频分块处理，生成 yaml 状态文件缓存各阶段结果，失败重试时按 FPS 降级回退（最终可退至纯音频）。支持通过 Tinyfish/DuckDuckGo/lrclib 做网络搜索与歌词查询，可注入自定义术语上下文，可生成 Jellyfin NFO 文件；另提供服务器/worker 分布式部署方案。需 Python 3.11+ 与 Gemini API Key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 调用 Gemini 对视频分块转录并生成时间轴同步的双语字幕
- yaml 状态文件缓存与断点续跑，失败按 FPS 分级回退
- 支持 Tinyfish/DuckDuckGo/lrclib 搜索工具与自定义术语上下文
- 可生成 Jellyfin 兼容的 NFO 文件（plot/chapters）

## 适用场景

- 给日语 VTuber 直播录像生成英文字幕
- 为带演唱表演的视频生成歌词翻译字幕
- 批量自动 ingest YouTube 视频并输出 Jellyfin 媒体库元数据

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L6: **AI Sub** uses Google's Gemini AI to automatically transcribe and translate videos into audio-synchronized, bilingu
> L8: It handles fast Japanese speech, livestream banter, video game terms, and live singing performances with high timing

## 星数曲线

```mermaid
xychart-beta
    title "FlippFuzz/ai-sub 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-03 15 → 2027-01-01 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `6f20a607ae67` · [字段定义](../../DATASET.md)*
