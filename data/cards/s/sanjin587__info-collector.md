# sanjin587/info-collector

⭐ 15 · Python · MIT · 推送 2026-10-31 · [GitHub](https://github.com/sanjin587/info-collector) · 个人维护 · 中文 README

**给创作者/研究者：把社媒帖文和视频转成 Markdown 与逐字稿并归档**

一个以 `scripts/collector.py` 为统一入口的采集工作流：将 X（Twitter）帖文转 Markdown，将抖音/小红书/视频号等平台的视频或本地音视频转为带来源的逐字稿，并可归档到 Obsidian 或配置凭证后同步飞书。搜索与批量采集通过可选上游组件 agent-reach、MediaCrawler 提供，本仓库负责入口、转录、降级策略与自动化；平台可用性取决于上游工具、登录状态和平台规则。同时可作为 Claude Code Skill 加载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- X 帖文/长推文/Article 转 Markdown，输出 article.md 与原始 tweet_data.json
- 本地离线 Whisper 转录（支持 CPU/GPU），十余种音视频格式，另可选 Paraformer 在线 API
- 三层架构：可选接入 agent-reach 搜索与 MediaCrawler 批量采集，统一入口做链接识别、转录、降级与归档
- 支持写入飞书多维表格与 Obsidian 知识库，按 URL 去重

## 适用场景

- 把抖音/B站/小红书视频整理成可检索的逐字稿素材
- 将 X 上的帖子与长文保存为 Markdown 归档
- 把本地 MP4/MP3 文件转成可搜索文字
- 将采集的结构化资料同步到飞书多维表格或 Obsidian

## 场景标签

`工作流自动化` `语音识别` · 领域:效率与自动化

## 证据(README 行号)

> L3: **X 帖文转 Markdown、抖音/小红书视频转逐字稿的开源工具工作流。** 输入可访问的链接或你已取得的本地媒体，生成带来源、可检查的文字，再按需归档到 Obsidian 或同步到飞书；也可接入外部搜索和批量采集工具。
> L57: 🏭 加工层   → AI 转录 + 飞书入库 + Obsidian 归档
> L147: - **Whisper** — 模型文件准备好后可在本地离线转录，支持 CPU/GPU

## 星数曲线

```mermaid
xychart-beta
    title "sanjin587/info-collector 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-04", "2026-12-19", "2026-12-29"]
    y-axis "stars" 12 --> 16
    line [13, 14, 15, 15]
```

2026-11-30 13 → 2026-12-29 15（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `15ffc1104564` · [字段定义](../../DATASET.md)*
