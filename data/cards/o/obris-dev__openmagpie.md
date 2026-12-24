# obris-dev/openmagpie

⭐ 132 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/obris-dev/openmagpie) · [官网](https://www.openmagpie.ai) · 组织维护

**自托管社交聆听工具：本地 LLM 按自然语言标准筛选社媒提及**

监控 X/Twitter、YouTube、Reddit、Hacker News、RSS/Atom、Product Hunt 等来源，用户将来源组织成 feed 并用自然语言描述关注标准，本地或托管 LLM 通过 OpenAI 兼容 /v1 端点对每条新帖打分，命中的帖子投递到 webhook 或日志。采用 BYO LLM 架构（不捆绑模型），支持 Ollama/vLLM/llama.cpp/LM Studio 等运行时。服务端通过 curl|sh 脚本以 Docker Compose 部署，提供 magpie CLI（含 token 认证）与 magpie-admin 管理命令（备份/升级/密钥轮换），UI 尚在开发中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言描述关注标准，LLM 对每条新帖打分过滤（semantic_filter + 阈值）
- BYO LLM：任何 OpenAI 兼容 /v1 端点均可（Ollama/vLLM/llama.cpp/LM Studio/托管 API）
- 四阶段流水线后台调度（拉取/触发/运行/摘要），单飞防堆积，数据在升级中保留
- 连接与 webhook 凭据以 SECRETS_ENCRYPTION_KEY 加密存储，支持密钥轮换

## 适用场景

- 跟踪各社媒平台上关于我产品的讨论与求助帖并当天回复
- 把目标社区帖子按自定义标准过滤后推送到我的 webhook
- 在没有浏览器的服务器上用 CLI 和 token 管理监控任务

## 场景标签

`网页抓取` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L19: You scan social platforms and community sites (X/Twitter, YouTube, Reddit, Hacker News, RSS feeds, and more) lookin
> L21: You curate sources into a feed, write a natural-language description of what's relevant (for example, "someone frus
> L86: OpenMagpie is BYO LLM; the dev stack doesn't bundle one. Whatever you already run almost certainly works, because *

## 星数曲线

```mermaid
xychart-beta
    title "obris-dev/openmagpie 星数(近 18 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 104 --> 134
    line [106, 107, 108, 110, 111, 113, 117, 118, 119, 120, 122, 126, 127, 128, 129, 130, 132, 132]
```

2026-11-25 106 → 2026-12-24 132（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `63db6c95552a` · [字段定义](../../DATASET.md)*
