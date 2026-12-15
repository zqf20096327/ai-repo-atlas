# amiriguesss/new-ai-checker

⭐ 16 · TypeScript · MIT · 推送 2026-10-19 · [GitHub](https://github.com/amiriguesss/new-ai-checker) · 个人维护

**面向 AI 从业者：5 分钟轮询各大实验室博客，推送新模型发布到 Telegram**

部署在 Cloudflare Workers 上的无服务器监控程序，每 5 分钟通过 Cron Triggers 轮询 9 家发布商（OpenAI、DeepMind、Hugging Face、NVIDIA、Anthropic、Meta AI、xAI 等）的 RSS/Atom 与 HTML 页面，用基于评分的分类器区分真正的模型发布与客户案例、合作等噪音，仅向 Telegram 推送新模型消息。状态与去重存于 Workers KV（一年 TTL），带重试、限速处理、失败告警与每日心跳。运行需 Node.js 22+、Cloudflare 账号与 Telegram bot token。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每 5 分钟轮询 9 个来源的 RSS/Atom 与 HTML 页面
- 评分式分类器（仅依据标题打分）过滤非发布类内容
- Workers KV 去重（一年 TTL）与失败告警、每日心跳监控
- 每源每次最多 3 条推送，配合 ETag 避免 304 重复下载

## 适用场景

- 在 Telegram 上第一时间收到新模型发布通知
- 过滤掉 AI 实验室博客中的营销与合作类帖子
- 跟踪多个高流量的 ML 社区信息源而不被刷屏

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L16: **AI Radar** is a serverless Cloudflare Worker that polls the blogs and RSS feeds of major AI labs every 5 minutes 
> L51: Each headline is scored rather than keyword-matched:
> L62: An item is announced at a score of **3 or higher**, or **2 or higher** for versioned announcements. The classifier 

## 星数曲线

```mermaid
xychart-beta
    title "amiriguesss/new-ai-checker 星数(近 4 点)"
    x-axis ["2026-11-29", "2026-12-13", "2026-12-14", "2026-12-15"]
    y-axis "stars" 12 --> 17
    line [13, 14, 16, 16]
```

2026-11-29 13 → 2026-12-15 16（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `7e7de5f04500` · [字段定义](../../DATASET.md)*
