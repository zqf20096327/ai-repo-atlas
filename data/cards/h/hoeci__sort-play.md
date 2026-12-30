# hoeci/sort-play

⭐ 190 · JavaScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/hoeci/sort-play) · 个人维护

**为 Spotify 桌面端提供排序、过滤与播放列表生成的 Spicetify 扩展**

以 Spicetify 扩展形式运行在 Spotify 桌面客户端内，为播放列表、专辑和艺人页面提供多种排序维度（播放次数、发行日期、Last.fm scrobbles、BPM 等音频特征）、快捷过滤器（去重、下架曲目、发行类型）、自定义数据列、右键菜单工具（生成完整专辑目录播放列表、查看 Last.fm 详情）以及一键生成多种播放列表（Top Tracks、新发行、发现混音）并支持定时自动更新。面向 Spotify 桌面端重度用户，需通过 Spicetify 安装；部分排序功能依赖 Last.fm 用户名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按播放次数、发行日期、BPM/能量等多种指标排序播放列表与专辑
- 交互式去重管理器：精确/疑似重复检测、试听对比、导出 Text/JSON
- 从艺人页面加载完整作品集并按可配置模式智能去重
- 一键生成 Top Tracks、发现混音、Last.fm 邻居混音等播放列表并支持定时更新

## 适用场景

- 整理并去重我的 Spotify 播放列表
- 按 BPM 或能量曲线安排跑步/派对歌单顺序
- 基于听歌历史和 Last.fm 数据发现新音乐
- 生成关注艺人的新发行播放列表并定期自动更新

## 场景标签

 · 领域:音乐/桌面工具

## 证据(README 行号)

> L5: *A Spicetify extension that adds powerful sorting, filtering, UI features, and more to the Spotify desktop client.*
> L30: * **Taste Match:** Sorts tracks by how well they align with your unique listening history and personal taste profil
> L118:  * **Recent Taste:** Recommendations based on your recent listening habits.

## 星数曲线

```mermaid
xychart-beta
    title "hoeci/sort-play 星数(近 11 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-13", "2026-12-17", "2026-12-19", "2026-12-21", "2026-12-27", "2026-12-30"]
    y-axis "stars" 179 --> 191
    line [180, 181, 182, 183, 184, 185, 184, 185, 186, 189, 190]
```

2026-12-01 180 → 2026-12-30 190（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `483f2de8f8a4` · [字段定义](../../DATASET.md)*
