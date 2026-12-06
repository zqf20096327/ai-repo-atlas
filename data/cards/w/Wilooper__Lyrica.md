# Wilooper/Lyrica

⭐ 106 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/Wilooper/Lyrica) · [官网](https://test-0k.onrender.com) · 个人维护

**面向 Web 应用的多源歌词聚合 API，附 AI 翻译**

Flask REST API，聚合 LRCLIB、Genius、Apple Music、YouTube Music、NetEase 等 8 个歌词来源，支持纯文本、LRC 行级、逐词卡拉OK与音节级同步时间戳，提供歌曲自动补全端点与心情/情绪元数据。缓存为 L1 内存 LRU + L2 Redis + L3 磁盘三级结构。可选开启基于 Groq LLM 的实时翻译与罗马化。通过 Docker Compose 或 Python 虚拟环境部署，v2-beta 处于测试分支、官方建议生产环境使用 v1.5。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 个歌词源聚合与默认回退序列（LRCLIB→Lrcmux→Genius→…）
- 行级/逐词/音节级三档同步时间戳（LRC、Karaoke、Apple Music AMP）
- L1 内存 + L2 Redis + L3 磁盘三级缓存
- 可选 Groq LLM 实时翻译与罗马化

## 适用场景

- 卡拉OK播放器获取逐词高亮时间轴
- 音乐流媒体客户端接入统一歌词 API
- 无障碍跟读工具使用行级同步歌词
- 给歌词加翻译与罗马化字幕

## 场景标签

`网页抓取` `AI 写作` · 领域:效率与自动化

## 证据(README 行号)

> L5:  High-performance, multi-provider lyrics aggregation API for plain, synchronized (LRC), word-level, and syllable-lev
> L26: - 🤖 **AI Translation & Romanization**: Real-time lyrics translation and script transliteration via Groq LLMs.

## 星数曲线

```mermaid
xychart-beta
    title "Wilooper/Lyrica 星数(近 18 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 66 --> 109
    line [69, 83, 86, 87, 90, 91, 93, 95, 96, 98, 99, 100, 101, 102, 103, 104, 106, 106]
```

2026-11-06 69 → 2026-12-06 106（+37）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `5b6a23e3d33b` · [字段定义](../../DATASET.md)*
