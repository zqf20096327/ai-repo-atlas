# LeahyCC/musimo

⭐ 191 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/LeahyCC/musimo) · [官网](https://musimo.app) · 个人维护

**自托管音乐库：管理自有曲库并下载、播放**

自托管音乐库应用：将用户自有音乐文件组织为可浏览曲库，支持搜索（检索/专辑/艺人/播客）、无缝播放、歌词、播放列表与 MilkDrop 可视化；对有权保留的音乐提供匹配、下载、转换、打标、归档的流水线；内置由本地 Ollama 模型驱动的选曲助手 Octive，按自然语言生成队列。React + FastAPI + SQLite，Docker 运行，无账户无统计；无内置登录，需置于代理或私有网络后方可外网访问。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本地 Ollama 模型驱动的选曲助手，请求留在本机
- 下载流水线（match/download/convert/tag/move）每步可视化
- MilkDrop 可视化器与波形进度条
- 可从 Navidrome 导入播放列表、喜欢与播放次数

## 适用场景

- 在自己电脑上浏览和播放自有音乐收藏
- 为已拥有权利的音乐补齐缺失曲目并自动打标归档
- 从 YouTube/Bandcamp/SoundCloud 等链接保存内容

## 场景标签

 · 领域:媒体/自托管工具

## 证据(README 行号)

> L5: A music app for the collection you own. It runs on your own computer and plays in any browser, on your desktop or yo
> L72: Octive, a small pet on the player, builds a queue from your library: "an hour of 90s rock", "songs I haven't played

## 星数曲线

```mermaid
xychart-beta
    title "LeahyCC/musimo 星数(近 8 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 190 --> 201
    line [196, 200, 199, 197, 195, 194, 193, 191]
```

2026-12-09 196 → 2026-12-27 191（-5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `ec1636fc3a94` · [字段定义](../../DATASET.md)*
