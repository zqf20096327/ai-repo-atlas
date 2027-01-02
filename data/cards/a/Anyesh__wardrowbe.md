# Anyesh/wardrowbe

⭐ 1,005 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Anyesh/wardrowbe) · [官网](https://wardrowbe.com) · 个人维护

**自托管 AI 衣柜管理应用：拍照入库并推荐穿搭**

自托管的衣柜管理应用，技术栈为 Next.js 14 前端 + FastAPI 后端 + PostgreSQL + Redis。用户上传衣物照片后由视觉模型自动提取颜色、款式等标签，文本模型按天气、场合生成每日穿搭建议，可通过 ntfy/Mattermost/email 定时推送。支持家庭成员多衣柜、穿着记录与统计。AI 服务通过任意 OpenAI 兼容 API 接入，可配置 Ollama 本地运行；内部 AI 可整体或按能力关闭，相关功能转为手工操作或交由外部 agent。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 视觉模型自动提取衣物颜色、图案、风格标签
- 基于天气与场合的穿搭推荐，支持定时通知推送
- 支持 OpenAI、Ollama、LocalAI 等任意 OpenAI 兼容 API
- 内部 AI 可关闭运行，支持 10 种界面语言

## 适用场景

- 拍照整理家里所有成员的衣物并统一管理
- 每天收到结合天气的穿搭建议
- 在树莓派等本地硬件上离线运行衣柜管理

## 场景标签

 · 领域:生活/自托管应用

## 证据(README 行号)

> L33: Self-hosted wardrobe management with AI-powered outfit recommendations. Take photos of your clothes, let AI tag the
> L44: - **Works with any AI** - OpenAI, Ollama, LocalAI, or any OpenAI-compatible API
> L144: Internal AI is optional. Set `AI_INTERNAL_ENABLED=false` to run the backend with

## 星数曲线

```mermaid
xychart-beta
    title "Anyesh/wardrowbe 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 888 --> 1010
    line [898, 904, 906, 908, 912, 919, 922, 924, 927, 929, 936, 937, 939, 944, 946, 949, 953, 960, 965, 972, 975, 979, 983, 994, 997, 1000, 1000]
```

2026-12-04 898 → 2027-01-02 1,000（+102）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `b8e5fdec328c` · [字段定义](../../DATASET.md)*
