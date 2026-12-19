# mvdctop/Movie_Data_Capture

⭐ 7,463 · 推送 2026-12-13 · [GitHub](https://github.com/mvdctop/Movie_Data_Capture) · [官网](https://www.mvdc.top) · 个人维护 · 中文 README

**给家庭媒体库用户的 AI 影视元数据刮削与 NFO 整理工具**

MDC 将电影与剧集文件整理为本地媒体库：按可配置顺序匹配元数据源（如 TMDB），在视频旁写入 XML NFO 与海报等同人图片，并支持原位整理、移动、硬链接、符号链接与 STRM 五种文件处理模式。AI 部分用于识别杂乱文件名中的片名/年份/集数/番号并重试匹配，以及从用户提供的工作页面做快速或深度解析；AI 功能需用户自带 API key（BYOK），网页解析需 Chrome。提供 Windows/macOS 应用与 Docker（NAS），媒体浏览器免费，在线刮削按订阅付费。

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

- AI 文件名识别杂乱文件名中的标题、年份、集数与番号并重试匹配（BYOK）
- 写入 XML NFO 与海报/同人图，供 Plex/Emby/Jellyfin/Kodi 直接扫描
- 五种源文件处理模式：原位、移动、硬链接、符号链接、STRM
- 免费媒体浏览器可浏览、搜索并编辑已有 NFO 与海报墙

## 适用场景

- 把下载目录里的杂乱命名影片整理成媒体服务器可识别的库
- NAS 上不动原文件，用硬链接/STRM 建立独立媒体库
- 修复已有 NFO 库中缺失的海报与元数据字段
- 批量番号文件按目录源匹配元数据

## 场景标签

 · 领域:媒体服务器/家庭实验室工具

## 证据(README 行号)

> L17: MDC uses AI to identify titles, years, episode markers or catalog IDs buried in messy filenames packed with release
> L67: 1. Set the lookup order for your media type. Use TMDB for general movies and TV, or a configured catalog source for
> L105: **Do I need an AI key for ordinary scraping?** Standard matching uses configured metadata sources. A source-specif

## 星数曲线

```mermaid
xychart-beta
    title "mvdctop/Movie_Data_Capture 星数(近 20 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 7447 --> 7464
    line [7450, 7449, 7452, 7448, 7450, 7449, 7448, 7449, 7450, 7451, 7449, 7451, 7452, 7453, 7454, 7458, 7459, 7460, 7462, 7463]
```

2026-11-20 7,450 → 2026-12-19 7,463（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `4e0dcd54df7d` · [字段定义](../../DATASET.md)*
