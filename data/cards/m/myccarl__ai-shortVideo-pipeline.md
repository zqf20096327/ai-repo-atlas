# myccarl/ai-shortVideo-pipeline

⭐ 854 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/myccarl/ai-shortVideo-pipeline) · [官网](https://myccarl.github.io/ai-shortVideo-pipeline/) · 个人维护 · 中文 README

**自托管 AI 短视频工作台：一个想法生成成片**

自托管的短视频生成工作台：在画布上关联主角、场景与道具，逐镜头生成、审阅与局部重拍，可将产品照片转为带配音、字幕、价格卡的带货视频。流水线覆盖脚本撰写、事实收集、分镜、配音定时与逐镜头生成，支持按工作区隔离的多客户订单与移动端审阅。后端为 Python API 与 Java 网关，前端 Vue，通过 docker compose 一键启动；生成调用外部模型 API，需配置各家密钥；成本在生成前给出估算。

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

- 画布关联主角/场景/道具，仅标记受影响镜头重拍
- 24 个效果模板与支持时长/画幅估算
- 模型可配置（Kling/Seedance 等），普通片段支持有序 fallback
- 多客户工作区、逐条计费与月度限额

## 适用场景

- 把产品照片做成带配音字幕的竖屏带货视频
- 用一致角色逐镜头生成短剧或解说片
- 以订单流程管理客户视频的审阅与交付

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L43:  Click a poster to play a three-shot sample. Each film combines Kling Image 4.0 keyframes, Kling 4.0 Flash clips, C
> L112: |🏢 **Multi-customer** Username/password sign-in, one workspace per customer, isolated data and separate limits.|🔌 
> L149: git clone https://github.com/myccarl/ai-shortVideo-pipeline.git

## 星数曲线

```mermaid
xychart-beta
    title "myccarl/ai-shortVideo-pipeline 星数(近 23 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 840 --> 919
    line [873, 879, 885, 889, 894, 899, 902, 907, 911, 912, 913, 867, 868, 871, 846, 847, 848, 849, 848, 849, 852, 853, 854]
```

2026-12-01 873 → 2026-12-30 854（-19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 low · 依据 README sha `ba6f383114be` · [字段定义](../../DATASET.md)*
