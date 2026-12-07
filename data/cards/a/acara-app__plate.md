# acara-app/plate

⭐ 42 · PHP · NOASSERTION · 推送 2026-12-05 · [GitHub](https://github.com/acara-app/plate) · [官网](https://plate.acara.app) · 组织维护

**可自托管的健康 AI 问答与营养规划平台**

基于 Laravel 13 + React/Inertia 的自托管健康 AI agent 平台：回答健康问题、接入个人健康数据（血糖、睡眠、活动、用药等）、提供 AI 营养师、AI 膳食规划、食物照片识别、Telegram 聊天记录入口及 Apple Health 同步。架构上 web 层无状态、AI 调用走队列异步执行、结果经 WebSocket 流式返回。定位既是面向个人的健康助手，也是开发者的参考实现；附带医疗免责声明，非医疗器械，iOS 伴侣应用源码未公开。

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

- AI agent 支持健康问答、AI 营养师、AI 膳食规划与购物清单生成
- Telegram bot 将自然语言（如血糖、胰岛素记录）解析为结构化条目
- 多模态食物照片识别：识别条目、估算份量与热量/宏量营养素
- 异步 agent 架构：队列执行模型调用，WebSocket 流式输出，状态存于 PostgreSQL

## 适用场景

- 自托管个人健康问答与日常信号追踪
- 为糖尿病等人群生成血糖感知的膳食建议与食物清单
- 通过 iPhone 同步 Apple Health 数据并纳入 AI 上下文
- 开发者参考如何用 Laravel 构建带安全防护的健康 agent

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L11: Acara Plate is a self-hostable health AI agent platform for asking health questions, connecting personal health dat
> L24: For developers, Plate is a working reference: a Laravel app that shows how to build health agents, ingest device an
> L65: Acara Plate is a Laravel 13 application with a React/Inertia frontend and a comprehensive health AI agent built on 

## 星数曲线

```mermaid
xychart-beta
    title "acara-app/plate 星数(近 6 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-15", "2026-12-03", "2026-12-07"]
    y-axis "stars" 35 --> 43
    line [36, 39, 38, 41, 42, 42]
```

2026-11-07 36 → 2026-12-07 42（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `0c34a927ab8b` · [字段定义](../../DATASET.md)*
