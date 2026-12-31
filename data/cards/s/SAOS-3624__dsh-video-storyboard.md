# SAOS-3624/dsh-video-storyboard

⭐ 676 · JavaScript · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/SAOS-3624/dsh-video-storyboard) · [官网](https://github.com/SAOS-3624/dsh-video-storyboard) · 个人维护 · 中文 README

**给 DSH 插件生态做视频分镜：一张宫格图+时间码清单供模型读**

DeepSeek Harness（DSH）的视频理解插件，提供八个工具：video_storyboard 按切点密度分档生成宫格分镜图与按时间对齐的文本清单，video_zoom 放大某段，另有探测、定位、硬字幕裁剪、B 站索引/弹幕、历史图片压缩、手册等工具。依赖系统 ffmpeg，转写可选（默认 sherpa/paraformer 本地 ASR，可选 funasr）。通过 dsh plugin 安装；桌面版 profile 需源码安装。项目不托管视频内容，下载授权由用户自行确认。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一帧=一个镜头，格子大小按切点密度分 8 档，DP 按行打包并裁到内容
- 六个 strategy 档位控制 token 成本，auto 按时长定预算挑最省档
- 附 video_zoom/video_locate/video_subtitles 等共八个工具
- 本地 ASR（sherpa paraformer-zh int8）可选提供台词转写

## 适用场景

- 让 DSH 里的 agent 回答'第几分钟发生了什么'这类视频问题
- 长视频先出索引图定位、再放大关键段读细节
- 分析 B 站视频的弹幕内容与节奏
- 贴 yt-dlp 支持的链接或直接喂本地视频文件

## 场景标签

`多模态` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L177: dsh plugin --profile web add dsh-video-storyboard       # 装插件，然后重启 DSH
> L48: |`video_probe`|只读容器头：多长、分辨率、帧率、有没有音轨/字幕、已分析过没有|**第一次接触一部片子时先调它**，不花图片 token|

## 星数曲线

```mermaid
xychart-beta
    title "SAOS-3624/dsh-video-storyboard 星数(近 22 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-31"]
    y-axis "stars" 607 --> 682
    line [613, 619, 623, 625, 626, 628, 630, 632, 638, 643, 645, 646, 651, 652, 656, 658, 659, 664, 667, 668, 669, 676]
```

2026-12-01 613 → 2026-12-31 676（+63）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `50b70db2f343` · [字段定义](../../DATASET.md)*
