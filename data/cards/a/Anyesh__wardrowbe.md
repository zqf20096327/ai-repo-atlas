# Anyesh/wardrowbe

⭐ 1,000 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Anyesh/wardrowbe) · [官网](https://wardrowbe.com) · 个人维护

**自托管 AI 衣橱管理应用：拍照入库并推荐穿搭**

自托管的衣橱管理应用，前端 Next.js、后端 FastAPI，部署于 PostgreSQL+Redis。用户上传衣物照片后由视觉模型提取颜色、图案、款式等细节，文本模型根据天气、场合与个人偏好生成每日穿搭建议，支持洗涤跟踪、穿着记录、统计数据、家庭成员衣橱与 10 种界面语言。AI 部分通过任意 OpenAI 兼容 API 接入，可用 Ollama 本地运行；也支持完全关闭内部 AI，手动添加衣物与搭配仍可用。通过 Docker Compose 部署，另提供 Kubernetes 清单与 iOS/Android 客户端。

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

- 照片上传后由视觉模型自动提取衣物颜色、图案、款式
- 按天气、场合与偏好生成穿搭建议，支持 ntfy/Mattermost/email 每日推送
- 支持任意 OpenAI 兼容 API，可用 Ollama 免费本地运行
- 内部 AI 可整体或按能力关闭，手动管理功能不受影响

## 适用场景

- 把家里所有衣物拍照入库并统一管理
- 每天收到结合天气与场合的穿搭建议
- 自托管部署，衣物数据保留在自己的硬件上
- 为家庭成员分别管理衣橱并记录穿着历史

## 场景标签

 · 领域:生活/自托管应用

## 证据(README 行号)

> L33: Self-hosted wardrobe management with AI-powered outfit recommendations. Take photos of your clothes, let AI tag the
> L43: - **Fully self-hosted** - Your data stays on your hardware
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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `2fd6ede02c1c` · [字段定义](../../DATASET.md)*
