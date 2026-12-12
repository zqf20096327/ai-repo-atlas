# mvdctop/Movie_Data_Capture

⭐ 7,453 · 推送 2026-12-10 · [GitHub](https://github.com/mvdctop/Movie_Data_Capture) · [官网](https://www.mvdc.top) · 组织维护

**给 NAS 影音用户：把杂乱文件名整理成带 NFO 的媒体库**

MDC 面向本地与 NAS 影音库用户，将杂乱命名的视频匹配到 TMDB 等元数据源，在视频旁写入 XML NFO 与图片，供 Plex、Emby、Jellyfin、Kodi 直接扫描。文件名难以匹配时，AI 识别标题、年份、集数或番号线索并重试，也可粘贴作品页做快速/深度解析，保存前可人工审阅修正。AI 功能需自带 API key（BYOK），网页解析需 Chrome；注册后可免费刮削 50 个文件，在线元数据检索另有试用与付费方案。文件处理支持就地整理、移动、硬链接、软链接、STRM 五种模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 识别杂乱文件名中的标题/年份/集数/番号线索并重试匹配
- 提供作品页 URL 做快速或深度解析，保存前可审阅修正字段
- 硬链接/软链接/STRM 模式，不移动原文件即可组织媒体库
- 生成 NFO 与 artwork，供 Plex、Emby、Jellyfin、Kodi 扫描导入

## 适用场景

- 把下载目录里命名混乱的影视文件批量整理成带 NFO 与海报的媒体库
- NAS 或挂载盘上的影片不移动原文件，用硬链接/软链接建库
- 匹配失败时粘贴作品页让 AI 提取标题、演员、简介补全元数据
- 用海报墙浏览、筛选并编辑已有的 NFO 收藏

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L7: MDC organizes movie and TV files into a local media library. It matches filenames to metadata sources and saves an X
> L17: MDC uses AI to identify titles, years, episode markers or catalog IDs buried in messy filenames packed with release
> L105: **Do I need an AI key for ordinary scraping?** Standard matching uses configured metadata sources. A source-specif

## 星数曲线

```mermaid
xychart-beta
    title "mvdctop/Movie_Data_Capture 星数(近 18 点)"
    x-axis ["2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-12"]
    y-axis "stars" 7447 --> 7454
    line [7448, 7449, 7450, 7451, 7450, 7449, 7452, 7448, 7450, 7449, 7448, 7449, 7450, 7451, 7449, 7451, 7452, 7453]
```

2026-11-13 7,448 → 2026-12-12 7,453（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `ba04b7576474` · [字段定义](../../DATASET.md)*
