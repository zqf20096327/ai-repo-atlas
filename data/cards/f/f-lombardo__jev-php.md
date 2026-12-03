# f-lombardo/jev-php

⭐ 10 · PHP · LGPL-2.1 · 推送 2026-11-22 · [GitHub](https://github.com/f-lombardo/jev-php) · 个人维护

**PHP 库：类型安全地调用 Jev 分类 API 并解析结构化结果**

从 LLPhant 项目中抽取的社区 PHP 库，向 TypeSafe 的 Jev 分类 API 提供带类型的访问：发送文本状态并接收三种结构化答案——Noul（是/否分数）、Choice（标签+概率）、Score（量规分级评分），所有答案附带 inputTokens/outputTokens 用量元数据。要求 PHP 8.1+、Composer 与 Jev API key；另支持通过 LayaConfig 接入 Laya 决策引擎（含本地 docker laya-serve）。仓库开发与测试基于 docker compose 流程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | LGPL-2.1 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种问题类型返回强类型 value object：Noul/Choice/Score
- 每条答案附带 inputTokens/outputTokens 用量元数据
- 支持 Laya 决策引擎配置与 Jev 兼容 API 的本地 laya-serve
- 基于 PSR-18/PSR-17 的 HTTP 客户端可自定义

## 适用场景

- 对文本做是/否判断并按阈值取布尔结果
- 让模型从预设标签集中选择并读取概率与置信度
- 基于量规等级对文本做加权评分
- 在 PHP 项目中接入 Laya 本地实例的分类服务

## 场景标签

 · 领域:LLM 基础设施/API 客户端

## 证据(README 行号)

> L10: It focuses on a single use case: sending a state (typically text) and receiving structured answers through value ob
> L14: - **Choice** (selected label + probabilities)
> L15: - **Score** (rubric-based graded output)

## 星数曲线

```mermaid
xychart-beta
    title "f-lombardo/jev-php 星数(近 7 点)"
    x-axis ["2026-10-18", "2026-10-27", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-30", "2026-12-03"]
    y-axis "stars" 4 --> 11
    line [5, 8, 9, 5, 9, 10, 10]
```

2026-10-18 5 → 2026-12-03 10（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `dcccc544fb6b` · [字段定义](../../DATASET.md)*
