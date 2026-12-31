# craiglush/navidrome-vibe

⭐ 10 · Python · GPL-3.0 · 推送 2026-06-17 · [GitHub](https://github.com/craiglush/navidrome-vibe) · 个人维护

**为 Navidrome/Subsonic 自建服务器生成氛围歌单的工具**

自托管的 Navidrome/Subsonic 伴生应用：用户输入场景描述（如"雨天读书的晚上"），LLM 将其翻译为可读的音频特征区间（情绪、能量、舞曲度、BPM、体裁），与本地曲库的 essentia 音频分析结果匹配，经标准 Subsonic API 生成歌单，出现在所有 Subsonic 客户端中。匹配区间显式可查看可调整。LLM 默认走本地 Ollama，无需 GPU（分析在 CPU 上运行），也可一行配置指向 OpenAI 兼容端点或 Anthropic。需先扫描曲库一次，可选 Navidrome 插件提供定时"Vibe of the Day"。v0.1 早期阶段，仅在作者自己的 ~11k 曲库上验证过。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 自由文本经 LLM 转为显式可调的音频特征区间匹配
- essentia-tensorflow 提取 BPM/能量/舞曲度与 5 种情绪特征
- 默认本地 Ollama，兼容 OpenAI 端点与 Anthropic
- 标准 Subsonic API 建歌单，兼容任意 Subsonic 服务器

## 适用场景

- 给自己托管的音乐库按氛围自动建歌单
- 让 Navidrome 定时生成"今日氛围"歌单
- 在多个 Subsonic 客户端中获得一致的场景化播放列表

## 场景标签

 · 领域:音乐工具/自托管应用

## 证据(README 行号)

> L9: Type a scenario like *"rainy evening reading a book"* or *"Friday night pre-drinks"* and Vibe
> L12: matches them against an essentia analysis of your library, and creates a playlist that shows up

## 星数曲线

```mermaid
xychart-beta
    title "craiglush/navidrome-vibe 星数(近 2 点)"
    x-axis ["2026-12-27", "2026-12-31"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-27 10 → 2026-12-31 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `a0020c5d6113` · [字段定义](../../DATASET.md)*
