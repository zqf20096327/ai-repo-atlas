# HEEKDragonOne/play-way-blog

⭐ 3 · Java · GPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/HEEKDragonOne/play-way-blog) · [官网](https://tothefor.com/) · 个人维护 · 中文 README

**个人博客系统，内置本地模型做评论三态审核**

Material Design 风格的个人博客系统，前台博客与管理后台为两套 Vue 3 工程，后端基于 Java 17 + Spring Boot 3.2.6，数据层为 PostgreSQL、Redis 与 MinIO，Docker Compose 一条命令拉起六个服务。AI 部分是本地 Laya 服务加载自训练 play-way-v9 模型，对评论按违规、广告、诈骗三维打分，双阈值输出通过/拒绝/人工三态，拿不准时叠加敏感词引擎复核；全程不调外部 API、数据不出内网、纯 CPU 推理。其余功能含口令文件柜、可配置看门狗、站点外观热更新等。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 Laya 服务加载 play-way-v9 模型，评论三态判定（PASS/REJECT/MANUAL）
- 纯 CPU 推理，无需 GPU，数据不出内网
- S3 协议统一实现，MinIO/OSS/COS/OBS/AWS 配置切换
- Docker Compose 编排 nginx、backend、PostgreSQL、MinIO、Redis、Laya 六服务

## 适用场景

- 搭一套带自动评论审核的个人博客
- 内网环境下运行不调外部 API 的内容审核
- 需要口令式文件寄取功能的站点

## 场景标签

 · 领域:博客/内容管理系统

## 证据(README 行号)

> L18: **墨水记忆（Play-Way）** 是一款 Material Design 风格的个人博客系统。服务端基于 Java 17 +
> L21: **本地运行的 AI 内容审核**：内置 Laya 推理服务加载自训练的 `play-way-v9`
> L22: 模型，对每条评论从违规、广告、诈骗三个维度并行打分，按双阈值给出"通过 / 拒绝 / 人工复核"三态判定，模型拿不准时再交由敏感词引擎复核。全程不调用外部

## 星数曲线

```mermaid
xychart-beta
    title "HEEKDragonOne/play-way-blog 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-24 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `2f68492af736` · [字段定义](../../DATASET.md)*
