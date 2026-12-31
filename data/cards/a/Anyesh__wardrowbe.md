# Anyesh/wardrowbe

⭐ 997 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Anyesh/wardrowbe) · [官网](https://wardrowbe.com) · 个人维护

**自托管 AI 衣橱管理应用：拍照入库并生成穿搭建议**

自托管的衣橱管理应用，技术栈为 Next.js 前端 + FastAPI 后端 + PostgreSQL + Redis。用户上传衣物照片后由视觉模型自动提取颜色、款式等标签，文本模型按天气和场合生成每日穿搭建议；支持家庭成员多衣橱、穿着记录与评分、洗护跟踪、穿着分析统计，以及通过 ntfy/Mattermost/email 的定时通知。AI 通过任意 OpenAI 兼容 API 接入，支持 Ollama 本地模型；也可关闭内部 AI，改由外部 agent 或手工操作补全。提供 Docker Compose 与 Kubernetes 部署，另有 Google Play 与 App Store 移动客户端。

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

- 拍照入库，AI 自动提取衣物颜色、款式标签
- 按天气、场合匹配的每日穿搭建议与定时通知
- 兼容任意 OpenAI API 的服务（OpenAI/Ollama/LocalAI）
- 9 种界面语言，含简繁中文

## 适用场景

- 在家自托管管理全家人衣橱
- 每天收到结合天气的穿搭推荐
- 统计记录衣物的穿着频率与搭配偏好

## 场景标签

 · 领域:生活工具/个人管理

## 证据(README 行号)

> L33: Self-hosted wardrobe management with AI-powered outfit recommendations. Take photos of your clothes, let AI tag the
> L144: Internal AI is optional. Set `AI_INTERNAL_ENABLED=false` to run the backend with
> L157: wearing items and building outfits by hand all keep working. If an external agent

## 星数曲线

```mermaid
xychart-beta
    title "Anyesh/wardrowbe 星数(近 26 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 867 --> 1008
    line [878, 898, 904, 906, 908, 912, 919, 922, 924, 927, 929, 936, 937, 939, 944, 946, 949, 953, 960, 965, 972, 975, 979, 983, 994, 997]
```

2026-12-02 878 → 2026-12-31 997（+119）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `c0b2f7dbb347` · [字段定义](../../DATASET.md)*
