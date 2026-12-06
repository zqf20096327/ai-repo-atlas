# Claws-ZH/awesome-ai-api

⭐ 103 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/Claws-ZH/awesome-ai-api) · [官网](https://claws-zh.github.io/awesome-ai-api/) · 个人维护 · 中文 README

**200+ AI API 中转网关的策展清单与每日探测排行**

以 awesome-list 形式维护的 AI API 网关/中转站目录：每日定时对收录的 188 个网关探测 OpenAI 兼容 /v1/models 端点，记录模型数、引擎指纹（new-api/one-api 等）、延迟、支付方式与 30 天可用性，生成自动排行、分类目录与黑名单。提供中英双语、结构化 JSON 数据与基准测试脚本。面向需要选购 API 中转服务的开发者和付费用户，强调无付费排名，并提示中转行业跑路风险、建议小额充值验证。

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

- 每日自动探测 /v1/models 端点验证 API 真实性
- 排行评分公式公开于 scripts/generate_leaderboard.py
- 覆盖全球与中国市场，含支付宝/微信/加密货币支付分类
- 社区举报机制：两次独立举报进入 blacklist.json

## 适用场景

- 为项目挑选可用的 OpenAI 兼容 API 中转服务
- 查证某个中转站是否有真实 API 与稳定记录
- 按支付方式（微信/支付宝/国际卡/加密货币）筛选网关

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L6:  Awesome
> L18: We don't just list gateways — **we probe every one of them daily** for a real OpenAI-compatible `/v1/models` endpoi
> L66: **Total: 188 gateways** · 🔌 **92 with confirmed `/v1/models` endpoint** · 🟢 123 Verified · 🟡 4 Probable · 🧰 4 OSS ·

## 星数曲线

```mermaid
xychart-beta
    title "Claws-ZH/awesome-ai-api 星数(近 15 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-05", "2026-12-06"]
    y-axis "stars" 80 --> 105
    line [82, 87, 88, 89, 90, 91, 92, 93, 94, 98, 99, 100, 102, 103, 103]
```

2026-11-06 82 → 2026-12-06 103（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `602bb5eb275f` · [字段定义](../../DATASET.md)*
