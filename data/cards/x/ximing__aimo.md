# ximing/aimo

⭐ 25 · TypeScript · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/ximing/aimo) · [官网](https://aimo.plus) · 个人维护 · 中文 README

**自托管 AI 卡片笔记：随手记录，检索/关联/复习交给 AI**

面向个人用户的自托管卡片笔记应用，一张卡片记一个想法，数据留在用户自己的服务器或电脑。AI 功能包括自动摘要、基于 OpenAI Embedding 的语义搜索、笔记间关联发现与知识图谱可视化、「历史上的今天」推荐，以及内置间隔重复复习。Docker Compose 自动编排 MySQL 与应用，启动时自动建表；数据持久化在宿主机 data 目录。支持 Web、Tauri 桌面端（macOS/Windows/Linux）、Android APK 与鸿蒙源码，需配置 OpenAI API Key 才能使用 AI 功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 OpenAI Embedding 的语义搜索与 LanceDB 向量存储
- 自动发现笔记关联并构建可视化知识图谱
- 内置间隔重复复习与每日推荐
- Docker 三行部署，数据持久化于宿主机目录

## 适用场景

- 随手记卡片笔记，用语义搜索替代关键词检索
- 自托管私有知识库，数据留在自己机器上
- 把笔记作为 Agent 的私有记忆源
- 用间隔重复复习自己的笔记

## 场景标签

`知识库管理` `知识图谱` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L14: AI First 卡片笔记。随手记下想法，检索、关联和复习交给 AI；数据留在自己的机器上，也可以给 Agent 当私有记忆用。
> L20: 一张卡片一个想法。AI 是一等能力，不是后加的按钮。
> L56: - **桌面客户端** - Tauri 应用，打开 https://aimo.plus，支持 macOS、Windows、Linux

## 星数曲线

```mermaid
xychart-beta
    title "ximing/aimo 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-18", "2026-12-24", "2026-12-29"]
    y-axis "stars" 24 --> 28
    line [27, 26, 25, 25]
```

2026-11-30 27 → 2026-12-29 25（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `cde8c4ecd9a2` · [字段定义](../../DATASET.md)*
