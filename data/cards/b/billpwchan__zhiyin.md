# billpwchan/zhiyin

⭐ 15 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/billpwchan/zhiyin) · [官网](https://zhiyin.billpwchan.art/?ref=github) · 个人维护 · 中文 README

**为音乐听众生成每日歌单并解释选曲理由的应用**

从用户在 YouTube Music、网易云音乐或 QQ Music 点赞的歌曲出发，每天生成 30 首歌的播放列表：按音乐类型分组站点，从 YouTube Music 收集约 600 个候选，经图评分与音频模型过滤后由 Claude 打分并撰写选曲理由，评分低于 0.7 的不入选。提供 Web 播放器（含同步歌词与翻译）、自然语言描述生成站点、口味画像盘图，以及 SwiftUI iPhone 应用。运行需 Python 3.13、uv、YouTube Music 账号与 Claude Code，日常调用 Claude 花费约 $1–2/天；播放依赖能访问 YouTube 的网络。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Claude 对歌单打分（0.7 阈值）并为每首入选歌曲写理由
- MuQ-MuLan 音频模型对不喜欢的声音执行否决（不参与排序）
- 支持网易云/QQ 音乐链接粘贴导入，无需登录即可生成歌单吐槽
- 提供 Web 端与 SwiftUI iOS 端，支持英语/简体/繁体中文

## 适用场景

- 每天获得一份基于自己点赞记录的个性化歌单
- 用一句话描述场景（如雨天下午）快速生成站点
- 把自己的网易云/QQ 音乐喜好导入并在 YouTube 上播放
- 查看自己听歌历史的年度与曲风画像盘图

## 场景标签

`推荐系统` · 领域:学习与行业

## 证据(README 行号)

> L27: Claude, which reads it like an editor who has been through your whole library. Only the picks it rates 0.7 or highe
> L86: 1. Claude sorts your likes into stations, each with its scene, languages, seed songs and core artists.
> L105: Claude Code. Zhiyin calls Claude through the `claude` command: set

## 星数曲线

```mermaid
xychart-beta
    title "billpwchan/zhiyin 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-10", "2026-12-29"]
    y-axis "stars" 13 --> 16
    line [14, 15, 15]
```

2026-11-30 14 → 2026-12-29 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `4036443bf87d` · [字段定义](../../DATASET.md)*
