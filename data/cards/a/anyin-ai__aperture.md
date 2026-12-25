# anyin-ai/aperture

⭐ 32 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/anyin-ai/aperture) · 个人维护

**给品牌方监测自身在 AI 系统中的可见性**

自托管的 AI 可见性监测与分析系统：探测各 AI 系统对品牌的描述，测量 AI 爬虫与 AI 引荐在站点上的行为，并检查站点向它们提供了什么；结果转化为 briefs、草稿、告警与 agent 会话。架构为 Bazel 多语言单仓（Java/Rust/Python/Go/TypeScript 八个服务），使用 Temporal、Kafka、ClickHouse、Ory；支持 Docker Compose 单机部署，模型 key 由使用者自备（BYOK）。README 标明项目处于早期阶段（boot shipped，八项验收用例未完成），由一人维护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 探测 AI 系统对品牌的描述并测量 AI 爬虫与引荐流量
- BYOK：模型 key 归运行者所有，自托管部署
- 每个数字标注来源 surface 的获取方式（proxy 说明）
- 八个服务五种语言的单仓架构，事件做数据、工作流做任务

## 适用场景

- 追踪品牌在 ChatGPT、Perplexity、Google AI Overviews 中的呈现
- 分析站点获得的 AI 爬虫与 AI 引荐流量
- 将 AI 可见性结果转成内容简报与告警

## 场景标签

 · 领域:AI 可见性/品牌分析

## 证据(README 行号)

> L3: **AI visibility infrastructure.** How visible is a brand inside AI systems like ChatGPT, Google AI Overviews and Per
> L21: - **Answer three questions for a brand:** what do AI systems say about it, what do AI crawlers and AI referrals do 
> L23: - **Self-hosted and open.** One machine with Docker Compose is a supported install. Model keys belong to whoever ru

## 星数曲线

```mermaid
xychart-beta
    title "anyin-ai/aperture 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 31 --> 33
    line [32, 32]
```

2026-11-26 32 → 2026-12-25 32（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `7c5bed7f7abf` · [字段定义](../../DATASET.md)*
