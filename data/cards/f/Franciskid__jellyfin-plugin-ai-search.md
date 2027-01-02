# Franciskid/jellyfin-plugin-ai-search

⭐ 13 · C# · GPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/Franciskid/jellyfin-plugin-ai-search) · 个人维护

**Jellyfin 插件：对影片库做自然语言语义搜索与推荐**

为 Jellyfin 媒体服务器提供语义搜索能力的插件：读取库内影片、剧集与单集的元数据生成嵌入，保存在本地单个索引文件中，无需外部数据库。用户可按情绪、剧情、主题或模糊场景描述检索影片；内置搜索页新增 AI Search 结果行，弹窗支持长提示、基于观看历史的个性化推荐及每个结果的简短理由。可通过 Ollama 完全离线运行，也可接 OpenAI 或任意 OpenAI 兼容 API。需 Jellyfin 12（10.11 使用 1.1.1.0 版本）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从库元数据构建本地向量索引，18,000 条目检索约 2 ms
- 支持 Ollama 全离线运行或 OpenAI 及任意 OpenAI 兼容 API
- 基于观看历史的个性化推荐与 Surprise me 功能
- 支持法语和英语界面，可保存结果为播放列表

## 适用场景

- 用自然语言描述剧情或场景找回记不清片名的影片
- 家庭媒体服务器上获得基于观看历史的个性化片单
- 不希望元数据离开本地网络的离线语义检索

## 场景标签

`语义搜索` `推荐系统` · 领域:知识与检索

## 证据(README 行号)

> L3: AI Search is a Jellyfin plugin that lets you search your movies, TV shows, and individual episodes
> L5: episode with the Grail") instead of guessing an exact title. It builds a local vector index from
> L6: your library metadata and runs offline with Ollama or against OpenAI and any OpenAI-compatible API,

## 星数曲线

```mermaid
xychart-beta
    title "Franciskid/jellyfin-plugin-ai-search 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2027-01-01 13 → 2027-01-02 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `2290eb786a64` · [字段定义](../../DATASET.md)*
