# tuliren/readtube

⭐ 11 · TypeScript · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/tuliren/readtube) · [官网](https://read.tube) · 个人维护

**把 YouTube 订阅转成可读可搜索的新闻通讯自托管服务**

自托管的 Next.js 应用：将用户订阅的 YouTube 频道视频转录为可读页面，新视频以收件箱形式推送而非信息流；提供全文检索转录内容、高亮标注收藏，把订阅沉淀为个人知识库。部署栈为 Vercel + Postgres（pgvector 语义检索）+ Clerk 认证，LLM 与嵌入调用经 AI Gateway 路由，Bilibili 侧经 JustOneAPI 获取元数据与转录。许可证为 Elastic License 2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 视频自动转录为可读页面，收件箱式推送替代信息流
- 转录内容全文检索与语义检索（pgvector）
- 高亮标注，订阅沉淀为个人知识库
- 支持 Bilibili 通道获取元数据与转录

## 适用场景

- 订阅 YouTube 频道后以阅读方式消化视频内容
- 在转录文本中检索并回跳到视频对应位置
- 搭建自托管的个人知识库

## 场景标签

`语义搜索` `语音识别` `知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L12: - **Read instead of watch.** Each video is transcribed and turned into a clean, readable page — with the original v
> L29: - **Vercel**: Hosts the Next.js app, runs scheduled cron jobs, and routes LLM and embedding calls through the AI Ga

## 星数曲线

```mermaid
xychart-beta
    title "tuliren/readtube 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-24"]
    y-axis "stars" 10 --> 12
    line [11, 11]
```

2026-12-23 11 → 2026-12-24 11（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `0d4cf7a6dca0` · [字段定义](../../DATASET.md)*
