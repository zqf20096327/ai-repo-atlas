# obris-dev/openmagpie

⭐ 136 · Python · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/obris-dev/openmagpie) · [官网](https://www.openmagpie.ai) · 组织维护

**自托管社交聆听工具：LLM 过滤社区帖子中的相关提及**

自托管的开源社交聆听系统，聚合 X/Twitter、YouTube、Reddit、Hacker News、RSS/Atom、Product Hunt 等平台的公开讨论。用户用自然语言描述关注点，本地 LLM（通过任意 OpenAI 兼容端点调用）对每个新帖子打分，匹配项经 webhook、信号或日志交付。以 Docker 镜像部署，附 magpie CLI 管理 feed、watch、认证与回填，调度器分四阶段后台运行，支持自动升级且数据保留。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言相关性描述 + 本地 LLM 对新帖评分过滤
- 支持 Ollama/vLLM/llama.cpp/LM Studio 等 OpenAI 兼容端点，BYO LLM
- magpie CLI：feed/watch 创建、token 认证、backfill、magpie-admin 运维
- 四阶段后台调度、cron 式持续运行与保留数据的升级流程

## 适用场景

- 监控社交媒体上关于自家产品的讨论并及时回应
- 追踪特定技术问题的社区求助帖
- 替代人工翻看海量帖子的信息筛选

## 场景标签

 · 领域:社交媒体监控/内容过滤

## 证据(README 行号)

> L21: You curate sources into a feed, write a natural-language description of what's relevant (for example, "someone frus
> L86: OpenMagpie is BYO LLM; the dev stack doesn't bundle one. Whatever you already run almost certainly works, because *

## 星数曲线

```mermaid
xychart-beta
    title "obris-dev/openmagpie 星数(近 16 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30"]
    y-axis "stars" 111 --> 138
    line [113, 117, 118, 119, 120, 122, 126, 127, 128, 129, 130, 132, 133, 134, 135, 136]
```

2026-12-01 113 → 2026-12-30 136（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `bd12dd495d65` · [字段定义](../../DATASET.md)*
