# Claws-ZH/awesome-ai-api

⭐ 100 · Python · MIT · 推送 2026-11-28 · [GitHub](https://github.com/Claws-ZH/awesome-ai-api) · [官网](https://claws-zh.github.io/awesome-ai-api/) · 个人维护 · 中文 README

**面向开发者的 187 个 AI API 中转网关每日实测排行清单**

以 awesome-list 形式收录 187 个 AI API 网关（中转站），由每日定时任务对每个网关探测真实的 OpenAI 兼容 /v1/models 端点，结合可达性、延迟、30 天在线率等生成评分排行；按市场、特色、支付方式分类，提供黑白名单、基准测试脚本（scripts/benchmark.py）与 JSON 原始数据。内容双语（EN/中文），覆盖欧美与中国市场；新增网关通过 PR 提交，评分公式公开在 scripts/generate_leaderboard.py。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每日自动探测全部网关的 /v1/models 真实端点并生成排行
- 评分公式与基准测试脚本公开，原始数据有 Git 历史记录
- 按目标市场、特色（低延迟/隐私优先等）与支付方式分类
- 社区举报驱动的黑名单机制（两次独立报告+14 天响应期）

## 适用场景

- 在众多 API 中转站中按用例挑选接入网关
- 查找支持支付宝/微信付款或开发票的 Claude/GPT 接入渠道
- 提交自建网关进入排行或举报跑路网关

## 场景标签

`精选清单` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L18: We don't just list gateways — **we probe every one of them daily** for a real OpenAI-compatible `/v1/models` endpoi
> L66: **Total: 187 gateways** · 🔌 **90 with confirmed `/v1/models` endpoint** · 🟢 121 Verified · 🟡 4 Probable · 🧰 4 OSS ·

## 星数曲线

```mermaid
xychart-beta
    title "Claws-ZH/awesome-ai-api 星数(近 17 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 81 --> 101
    line [82, 83, 84, 83, 82, 87, 88, 89, 90, 91, 92, 93, 94, 98, 99, 100, 100]
```

2026-10-27 82 → 2026-11-29 100（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `dbc1337fb23e` · [字段定义](../../DATASET.md)*
