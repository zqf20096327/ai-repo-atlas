# mrmps/classifier-dev

⭐ 445 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/mrmps/classifier-dev) · [官网](https://classifier.dev) · 个人维护

**零样本文本分类 HTTP API：无需密钥即可获取标签与置信度**

一个通过纯 HTTP 提供零样本文本分类的服务与配套工程：输入文本，返回标签与校准置信度，单次请求最多 1,000 条文本。后端基于 TypeSafe 的 Jev 决策模型（约 150ms 返回概率），LLM 链作为 fallback；付费 key 可触发推理模型升级。仓库同时包含 npm 发布的 CLI（classify 命令）、Cloudflare Worker 自托管部署流程、按 IP 限流、agent feedback.now 协议端点与邮件告警。面向需要文本分类能力的开发者与 agent 用户。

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

- curl 即可调用：无需 API key 或注册，单请求最多 1,000 条文本
- Jev 决策模型返回校准置信度，>=0.9 时实测准确率 82%
- LLM fallback 链与 smart 层：低置信度答案由推理模型重答并标记 escalated
- 实现 feedback.now 协议，agent 可结构化报告问题

## 适用场景

- 对新闻标题、用户反馈等文本做垃圾/情感/主题分类
- 通过 CLI 对文件内容按自定义标签批量打标
- 自托管一套无需密钥的分类 API 服务
- 让 agent 在分类结果异常时提交结构化反馈

## 场景标签

 · 领域:文本分类/API 服务

## 证据(README 行号)

> L3: Zero-shot text classification. Plain text in, a label and a calibrated
> L49:  npm i -g classifier-dev
> L161: Both tiers answer from TypeSafe's Jev, a decision

## 星数曲线

```mermaid
xychart-beta
    title "mrmps/classifier-dev 星数(近 7 点)"
    x-axis ["2026-11-28", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-24", "2026-12-26", "2026-12-27"]
    y-axis "stars" 439 --> 446
    line [440, 441, 442, 443, 444, 445, 445]
```

2026-11-28 440 → 2026-12-27 445（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `6a7e4f1bbcb5` · [字段定义](../../DATASET.md)*
