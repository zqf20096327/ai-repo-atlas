# Anyesh/wardrowbe

⭐ 997 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Anyesh/wardrowbe) · [官网](https://wardrowbe.com) · 个人维护

**自托管 AI 衣橱管理应用：拍照入库并按天气/场合推荐穿搭**

基于 Next.js + FastAPI 的自托管衣橱管理应用：上传衣物照片后由视觉模型自动提取颜色、图案、款式并打标签，文本模型按天气、场合与用户偏好生成每日穿搭建议，支持家庭成员多衣橱、穿着记录与评分、洗护追踪、穿着统计分析和 ntfy/Mattermost/邮件的定时推送。AI 部分接入任意 OpenAI 兼容 API，可完全关闭内部 AI 后手动使用；通过 Docker Compose 部署，另提供 Kubernetes 清单与 iOS/Android 移动端应用。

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

- AI 视觉模型自动从衣物照片提取颜色、图案、款式
- 按天气、场合与偏好的每日穿搭推荐与定时推送
- 兼容任意 OpenAI API，支持 Ollama 本地离线运行
- 支持 10 种语言界面与家庭成员多衣橱

## 适用场景

- 拍照整理自己的衣物并获取每日穿搭建议
- 全家人的衣橱统一管理与穿着记录
- 内网自托管部署，数据留在自己硬件上

## 场景标签

 · 领域:生活/自托管应用

## 证据(README 行号)

> L33: Self-hosted wardrobe management with AI-powered outfit recommendations. Take photos of your clothes, let AI tag the
> L44: - **Works with any AI** - OpenAI, Ollama, LocalAI, or any OpenAI-compatible API
> L90: Wardrowbe works with any OpenAI-compatible API. You need two types of models:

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `360e2dc72f09` · [字段定义](../../DATASET.md)*
