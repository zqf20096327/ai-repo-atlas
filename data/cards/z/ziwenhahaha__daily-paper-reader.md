# ziwenhahaha/daily-paper-reader

⭐ 1,018 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/ziwenhahaha/daily-paper-reader) · [官网](https://ziwenhahaha.github.io/daily-paper-reader/) · 个人维护 · 中文 README

**给科研人员的 arXiv/OpenReview 每日论文推荐与 AI 阅读平台**

Fork 即用的个人论文追踪平台：每日自动抓取 arXiv、OpenReview、bioRxiv/medRxiv 等多源论文，按关键词与研究方向召回，经 embedding 检索与 Qwen3 重排、LLM 精排生成个性化日报，并输出中文翻译、速览、图表提取与精读长总结；阅读页支持论文 AI 问答与 Zotero 保存。部署依托 GitHub Actions 与 GitHub Pages，无需自备服务器；另提供本地调试后端脚本。使用需准备大模型 API Key 与 GitHub PAT。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每日抓取 arXiv/OpenReview 并生成个性化推荐日报（速读/精读分级）
- 论文页 AI 问答与中文翻译、速览、长总结自动生成
- GitHub Actions + Pages 零服务器部署，Fork 后配置即用
- 接入 9 大会议论文库检索与 90/365 天专题回溯

## 适用场景

- 每天追踪自己研究方向的新论文
- 搭建实验室团队共享的论文阅读主页
- 读论文时用 AI 问答并沉淀总结

## 场景标签

`推荐系统` `科研工具` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L130: - **🔎 Daily Paper Radar**：每日自动抓取 arXiv / OpenReview 新论文，持续追踪研究前沿。
> L133: - **💬 Ask While Reading**：支持 AI 论文问答，边读边问，沉淀私人讨论记录。
> L134: - **🚀 Zero-Server Deployment**：依托 GitHub Actions 自动更新、GitHub Pages 部署，无需额外服务器。

## 星数曲线

```mermaid
xychart-beta
    title "ziwenhahaha/daily-paper-reader 星数(近 15 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 1000 --> 1019
    line [1001, 1002, 1003, 1005, 1008, 1009, 1008, 1009, 1010, 1011, 1013, 1015, 1017, 1018, 1018]
```

2026-12-04 1,001 → 2027-01-02 1,018（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `c47d11b6283f` · [字段定义](../../DATASET.md)*
