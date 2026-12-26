# ximing/aimo

⭐ 25 · TypeScript · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/ximing/aimo) · [官网](https://aimo.plus) · 个人维护 · 中文 README

**自托管的 AI-first 卡片笔记，检索/关联/复习交给 AI**

自托管的卡片笔记应用：一张卡片记一个想法，AI 负责摘要、基于 OpenAI Embedding 的语义搜索、自动关联构建知识图谱、每日推荐与间隔重复复习。数据存放在自己的服务器或电脑上，可作为 Agent 的私有记忆源。Docker Compose 一键编排 MySQL 与应用并自动建表，也提供 macOS/Windows/Linux 桌面端、Android APK 与 PWA。注意许可证为 BSL 1.1，源码公开但非 OSI 开源，禁止做成竞品 SaaS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 OpenAI Embedding 的语义搜索与自动笔记关联知识图谱
- 间隔重复复习与「历史上的今天」每日推荐
- Docker Compose 一键部署，数据持久化在宿主机 data 目录
- 多端支持：Tauri 桌面端、Android APK、PWA

## 适用场景

- 随手记录想法，AI 自动摘要并发现笔记间关联
- 把零散卡片变成可复习的知识库（间隔重复）
- 在自己的服务器/NAS 上自托管私人笔记
- 作为 Agent 的私有记忆存储使用

## 场景标签

`知识库管理` `知识图谱` `语义搜索` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L14: AI First 卡片笔记。随手记下想法，检索、关联和复习交给 AI；数据留在自己的机器上，也可以给 Agent 当私有记忆用。
> L25: |AI|一等能力：检索、关联、复习、记忆|插件或后加|少或没有|
> L34: - **语义搜索** - 基于 OpenAI Embedding 的向量搜索，理解含义而非匹配关键词

## 星数曲线

```mermaid
xychart-beta
    title "ximing/aimo 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-18", "2026-12-24", "2026-12-26"]
    y-axis "stars" 24 --> 28
    line [27, 26, 25, 25]
```

2026-11-27 27 → 2026-12-26 25（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `7b2f396e59e9` · [字段定义](../../DATASET.md)*
