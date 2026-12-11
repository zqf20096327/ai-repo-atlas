# rrrrrredy/xiaoyuzhou-podcast

⭐ 10 · Shell · MIT · 推送 2026-06-23 · [GitHub](https://github.com/rrrrrredy/xiaoyuzhou-podcast) · 个人维护 · 中文 README

**小宇宙播客的下载转写总结 OpenClaw 技能**

面向 OpenClaw AI agent 的技能包：通过 iTunes Search API → RSS 管线获取小宇宙播客元数据与音频（不依赖浏览器抓取 SPA），用本地 faster-whisper 生成带时间戳的转写，再经 LLM 生成含主题、要点、金句与时间戳的结构化总结。支持代理路由与每步 3 次失败即停止的保护机制。通过 openclaw 命令或 git clone 安装到技能目录，需 Python3、curl 与上游代理。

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

- iTunes API → RSS 管线获取播客内容，无需浏览器抓取
- faster-whisper 本地转写并输出时间戳，不需外部 API
- 一键脚本 fetch_episode.sh 完成搜索到音频缓存全流程
- 支持代理路由与单步 3 次失败的自动停止

## 适用场景

- 转写小宇宙播客某一期并保存文字稿
- 让 AI agent 用自然语言获取并总结播客内容
- 提取播客中的金句与主题要点并定位时间戳

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L3: Xiaoyuzhou (小宇宙) podcast content fetcher, transcriber & summarizer.
> L5: > OpenClaw Skill — works with OpenClaw AI agents
> L9: Fetches public podcast metadata from Xiaoyuzhou (xiaoyuzhoufm.com) via the iTunes API → RSS feed pipeline, temporari

## 星数曲线

```mermaid
xychart-beta
    title "rrrrrredy/xiaoyuzhou-podcast 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-10 10 → 2026-12-11 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `103f3f1e1567` · [字段定义](../../DATASET.md)*
