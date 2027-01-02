# Li-Evan/BloomTutor

⭐ 405 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/Li-Evan/BloomTutor) · [官网](https://bloomtutor.app/) · 个人维护 · 中文 README

**给自学者的开源 AI 一对一家教，提供苏格拉底式自适应课程**

个性化学习工具，提供两种使用形态：CLI 模式以 Claude Code（或 DeepSeek Harness）技能运行，Web 模式为自托管单用户应用（Next.js + FastAPI + Docker）。流程为大纲→课程→标注→反馈→评估→总结，支持上传 PDF/文档/网页作为学习材料并生成知识包与来源引用，课程依据用户反馈自适应调整。模型层接任意 OpenAI 兼容 API，用户自带 API key；数据存于本地 SQLite/Postgres。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLI（Claude Code/DeepSeek Harness 技能）与自托管 Web 两种运行模式
- 自适应课程流：大纲→课程→反馈→评估→总结
- 支持 PDF/Office/EPUB/网页/文件夹导入并 grounded 到源引用
- 知识图谱基于 Wikipedia Vital Articles 快照定位课程位置

## 适用场景

- 围绕任意主题生成个性化课程并逐课学习
- 上传自己的 PDF/讲义，边读边提问并整理高亮笔记
- 通过苏格拉底式提问掌握概念，含末课评估与总结

## 场景标签

`文档问答` · 领域:知识与检索

## 证据(README 行号)

> L19: Open Bloom in your browser to start a topic course or ask questions as you read your own material. Public lessons a
> L34: |**CLI**|Claude Code (or DeepSeek Harness) + terminal|Power users who like Markdown editors|
> L73: The web app is a self-hosted, single-user tutor: no accounts, no billing. You bring an API key for any OpenAI-compa

## 星数曲线

```mermaid
xychart-beta
    title "Li-Evan/BloomTutor 星数(近 24 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 338 --> 410
    line [344, 348, 349, 354, 358, 359, 362, 363, 371, 374, 376, 378, 381, 383, 385, 387, 388, 390, 392, 395, 397, 402, 404, 404]
```

2026-12-04 344 → 2027-01-02 404（+60）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `64d071adc9a6` · [字段定义](../../DATASET.md)*
