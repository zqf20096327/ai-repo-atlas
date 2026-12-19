# ziwenhahaha/daily-paper-reader

⭐ 1,009 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/ziwenhahaha/daily-paper-reader) · [官网](https://ziwenhahaha.github.io/daily-paper-reader/) · 个人维护 · 中文 README

**面向研究者的每日 arXiv/OpenReview 论文推荐与 AI 阅读平台**

Fork 即用的论文追踪与阅读站点：通过 GitHub Actions 每日抓取 arXiv/OpenReview/bioRxiv 等来源新论文，按用户关键词做向量召回与重排生成个性化推荐，页面内提供中文翻译、速览、精读长总结、图表提取与 AI 论文问答。依托 GitHub Pages 部署无需服务器；深度配置需准备大模型 API Key 与 GitHub PAT，精读/回溯任务按 DeepSeek 实际用量计费，默认完整依赖安装 CPU 版 PyTorch。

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

- GitHub Actions 自动抓取与 GitHub Pages 零服务器部署
- 基于关键词的向量召回 + Qwen3 重排 + DeepSeek 精排的推荐流水线
- 论文页 AI 问答、长总结、中文翻译与 PDF 图表提取
- 支持 90天/365天专题回溯与 9 大会议论文库检索

## 适用场景

- 每天自动追踪自己研究方向的新论文
- 为实验室搭建共享的论文阅读主页
- 阅读论文时用 AI 问答并生成精读总结
- 按会议与年份检索历年顶会论文

## 场景标签

`推荐系统` `科研工具` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L114: - **🔎 Daily Paper Radar**：每日自动抓取 arXiv / OpenReview 新论文，持续追踪研究前沿。
> L117: - **💬 Ask While Reading**：支持 AI 论文问答，边读边问，沉淀私人讨论记录。
> L118: - **🚀 Zero-Server Deployment**：依托 GitHub Actions 自动更新、GitHub Pages 部署，无需额外服务器。

## 星数曲线

```mermaid
xychart-beta
    title "ziwenhahaha/daily-paper-reader 星数(近 19 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-19"]
    y-axis "stars" 976 --> 1012
    line [979, 981, 982, 983, 985, 987, 990, 992, 994, 996, 998, 1001, 1002, 1003, 1005, 1008, 1009, 1008, 1008]
```

2026-11-20 979 → 2026-12-19 1,008（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `40b7b94ba926` · [字段定义](../../DATASET.md)*
