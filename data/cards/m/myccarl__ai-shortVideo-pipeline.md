# myccarl/ai-shortVideo-pipeline

⭐ 854 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/myccarl/ai-shortVideo-pipeline) · [官网](https://myccarl.github.io/ai-shortVideo-pipeline/) · 个人维护 · 中文 README

**自托管 AI 短视频工作台：从创意/照片生成成片**

自托管的 AI 短视频制作流水线：从一个想法、一张照片或商品图出发，在画布上编排主角、场景与道具并关联到每个分镜，逐镜头生成、审阅与局部重拍，最终合成含配音、字幕、音乐的成片；另提供商品带货视频（价格卡、logo、卖点）与多客户工作区、预算与用量记录。机制上采用 Drafts 480p 先审后转 1080p、视频模型可配置与故障回退、逐项计费预估。架构为 Python API + Java Gateway + Vue 前端，通过 Docker Compose 一键启动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 画布统一编排主角/场景/道具，改动只标记受影响镜头重拍
- 24 个效果模板（运镜、转场、商品镜头），4–10 秒、9:16/1:1/16:9
- 视频模型可配置 Kling/Seedance 等，普通成片支持有序 fallback
- 多客户工作区、逐项计费、每月限额与订单-审阅-交付流程

## 适用场景

- 把商品照片和卖点做成 9:16 带货短视频
- 用固定角色批量产出有口播和字幕的短剧/解说片
- 给多个客户分别管理工作区、预算和改稿交付

## 场景标签

`视频生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L100: The whole film sits on one canvas. The lead, places and props are linked to each shot. Change one and the canvas f
> L114: |🏢 **Multi-customer** Username/password sign-in, one workspace per customer, isolated data and separate limits.|🔌 
> L174: > **Warning**: `WEB_FAKE_PIPELINE=1` replaces external LLM / Kling / TTS / BGM calls with deterministic local fake

## 星数曲线

```mermaid
xychart-beta
    title "myccarl/ai-shortVideo-pipeline 星数(近 23 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 840 --> 919
    line [879, 885, 889, 894, 899, 902, 907, 911, 912, 913, 867, 868, 871, 846, 847, 848, 849, 848, 849, 852, 853, 854, 854]
```

2026-12-02 879 → 2026-12-31 854（-25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `547abf98ef8b` · [字段定义](../../DATASET.md)*
