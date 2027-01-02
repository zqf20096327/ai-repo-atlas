# theoperatorlogs/operator-clipper

⭐ 155 · Python · GPL-3.0 · 推送 2026-11-28 · [GitHub](https://github.com/theoperatorlogs/operator-clipper) · [官网](https://theoperatorlogs.com) · 组织维护

**直播切片工具：AI 判选精彩时刻并发布 Shorts/Reels**

本地运行的直播与录播切片工具：通过 streamlink 监看 Twitch/YouTube/Kick 直播或扫描录播链接，从弹幕峰值、响度、笑声、面部表情等信号（MediaPipe 本地运行）提取候选片段，交给 Claude 判定是否值得发布、定起止点并生成标题、描述与标签，用 ffmpeg 裁成 1080x1920 竖版视频，可在本地审阅页编辑后发布到 YouTube Shorts 与 Instagram Reels。发布提供手动/自动模式、每日限额与静默时段，密钥存于系统钥匙串。发布内容须自行获得授权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多信号候选时刻检测：弹幕峰值、响度、笑声、表情、动作、语速
- Claude 判定片段价值并生成标题、描述、标签与屏幕文字
- 九维度评分（hook/emotion/humor 等）供排序
- 发布节奏控制：手动/自动模式、每日限额、静默时段、最低分数

## 适用场景

- 把自己直播中的观众反应片段裁成竖版短视频
- 扫描 Twitch VOD 批量生成可审阅的候选切片
- 按细分领域（游戏/播客/线下）用 niche 包定制标题与标签风格
- 多账号定时定量发布 Shorts 与 Reels

## 场景标签

`图像视频处理` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: Operator Clipper watches live streams (Twitch, YouTube, Kick) or past streams, finds the moments people react to, as
> L22: - Finds candidate moments from several signals: chat spikes (Twitch, YouTube and Kick chat), loudness, laughter, sc
> L23: - Sends each candidate window to Claude, which decides whether it is worth posting, picks the exact start and end, 

## 星数曲线

```mermaid
xychart-beta
    title "theoperatorlogs/operator-clipper 星数(近 24 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 73 --> 157
    line [80, 89, 97, 99, 104, 114, 119, 120, 123, 125, 129, 131, 134, 136, 137, 139, 142, 144, 146, 147, 148, 149, 150, 150]
```

2026-12-04 80 → 2027-01-02 150（+70）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `26e2d108ad50` · [字段定义](../../DATASET.md)*
