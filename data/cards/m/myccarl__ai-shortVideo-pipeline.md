# myccarl/ai-shortVideo-pipeline

⭐ 846 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/myccarl/ai-shortVideo-pipeline) · 个人维护 · 中文 README

**给内容创作者的端到端 AI 短视频生产流水线**

以 FastAPI 编排 + Spring Boot 网关构成的短视频生成系统：输入一个主题，经创意、视觉、音频、后期等七层流水线产出可发布视频，支持角色一致性、逐镜头审核与重生成、按租户计费与月度限额、多客户工作区隔离。默认使用 Kling 视频/图像模型，可配置多家聚合后端并按序回退；内置 CLIP 图文一致性门控与音画同步自动修复。部署依赖 Docker Compose、PostgreSQL、Redis、MinIO，可接飞书机器人。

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

- 七层解耦流水线：选题→创意→视觉→音频→后期→分发→优化
- Java 网关多模型故障转移与熔断（Resilience4j），按租户计量计费
- CLIP 图文一致性门控 + 四级音画同步自动修复策略
- 可插拔图像/视频后端按配置切换并带有序回退

## 适用场景

- 一个主题自动生成可发布的带货短视频
- 品牌吉祥物/固定角色贯穿多镜头的视频制作
- 自托管环境按客户隔离并控制视频生成预算
- 对同一分镜做视频模型 A/B 对比选型

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L3:  An open-source AI short-video factory: one topic in, a publish-ready video out
> L118: - **Seven-layer pipeline architecture**: Topic (L1) → Creative (L2) → Visual (L3) → Audio (L4) → Post-production (
> L119: - **Multi-model failover + circuit breaker**: Java gateway aggregates DeepSeek / Qwen / GLM with Resilience4j prot
> L126: - **Pluggable visual backends**: choose the image and video model by config (`VISUAL_IMAGE_PROVIDER` / `VISUAL_VID

## 星数曲线

```mermaid
xychart-beta
    title "myccarl/ai-shortVideo-pipeline 星数(近 23 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 840 --> 919
    line [846, 848, 851, 855, 862, 865, 869, 871, 873, 879, 885, 889, 894, 899, 902, 907, 911, 912, 913, 867, 868, 871, 871]
```

2026-11-20 846 → 2026-12-19 871（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `6a6837cb95ea` · [字段定义](../../DATASET.md)*
