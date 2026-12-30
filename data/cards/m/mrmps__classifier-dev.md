# mrmps/classifier-dev

⭐ 445 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/mrmps/classifier-dev) · [官网](https://classifier.dev) · 个人维护

**无需 API key 的零样本文本分类 HTTP 服务、CLI 与 MCP 服务器**

通过 Cloudflare Worker 提供零样本文本分类：输入纯文本，返回标签与校准置信度，单次请求最多 1,000 条文本，无需 key 或注册。上层 Classifier Long 支持对单份文档最多 10 个问题，需付费 workspace key。模型为 TypeSafe 的 Jev 决策模型，TypeSafe 不可用时回退到 LLM 链。仓库含可自行部署的 Worker 源码、npm 发布的 classify CLI 及后端推理服务部署说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零样本分类 HTTP API，无需 key，单请求最多 1,000 条文本
- Jev 决策模型返回校准置信度，约 150ms 响应
- npm 发布 classifier-dev CLI（bin: classify），无依赖实现
- 实现 feedback.now 协议（schema 1.1）接收 agent 反馈

## 适用场景

- 通过 curl 或 CLI 对文本做垃圾/情感/主题等标签分类
- 批量对新闻标题等文本做单请求多输入分类
- 让支持 feedback.now 协议的 agent 上报服务问题

## 场景标签

 · 领域:文本分类/API 服务

## 证据(README 行号)

> L3: Zero-shot text classification. Plain text in, a label and a calibrated
> L4: confidence out. Fast works without a key or signup and accepts up to 1,000
> L65:  src/index.ts routing, validation, tiers, LLM fallback chain, analytics

## 星数曲线

```mermaid
xychart-beta
    title "mrmps/classifier-dev 星数(近 7 点)"
    x-axis ["2026-12-01", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-24", "2026-12-26", "2026-12-30"]
    y-axis "stars" 439 --> 446
    line [440, 441, 442, 443, 444, 445, 445]
```

2026-12-01 440 → 2026-12-30 445（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `f809a9c0ab68` · [字段定义](../../DATASET.md)*
