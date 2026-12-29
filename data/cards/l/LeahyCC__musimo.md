# LeahyCC/musimo

⭐ 191 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/LeahyCC/musimo) · [官网](https://musimo.app) · 个人维护

**自托管音乐库：管理收藏、补全下载并播放**

运行在用户自己硬件上的自托管音乐应用，基于 React + FastAPI + SQLite，以 Docker 镜像分发。提供浏览器播放（无缝播放、歌词、波形进度条、MilkDrop 可视化）、两种桌面/手机布局、按库比对搜索，以及针对拥有版权曲目缺失部分的下载补全流水线（匹配/下载/转换/打标/移动）。附带 Octive 队列助手，使用用户自建的 Ollama 模型生成播放队列。无内置登录，README 建议置于带登录的代理或私有网络后。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 浏览器播放自有音乐文件，含无缝播放、同步歌词与 MilkDrop 可视化
- 缺失曲目补全流水线：匹配、下载、转换、打标、归档每步可见
- Octive 队列助手基于用户自建的 Ollama 模型，请求留在本机
- 支持从 YouTube、Bandcamp、SoundCloud 等粘贴链接保存，可从 Navidrome 导入

## 适用场景

- 在家里自己的电脑上搭建浏览器可访问的音乐库
- 对自己拥有版权的收藏补全缺失曲目并自动打标归档
- 用自然语言让本地模型按心情生成播放队列

## 场景标签

 · 领域:媒体/自托管应用

## 证据(README 行号)

> L30: Musimo turns your own files into a library you want to open. It runs on your hardware, with no Musimo account and n
> L72: Octive, a small pet on the player, builds a queue from your library: "an hour of 90s rock", "songs I haven't played

## 星数曲线

```mermaid
xychart-beta
    title "LeahyCC/musimo 星数(近 9 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-29"]
    y-axis "stars" 190 --> 201
    line [196, 200, 199, 197, 195, 194, 193, 191, 191]
```

2026-12-09 196 → 2026-12-29 191（-5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `1f5d698a1990` · [字段定义](../../DATASET.md)*
