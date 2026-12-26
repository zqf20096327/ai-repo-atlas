# Claws-ZH/awesome-ai-api

⭐ 109 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/Claws-ZH/awesome-ai-api) · [官网](https://claws-zh.github.io/awesome-ai-api/) · 个人维护 · 中文 README

**为开发者策展 200+ AI API 网关清单并每日探测真伪**

一份 awesome 类清单与每日自动排行榜：通过每日定时探测各网关的 OpenAI 兼容 /v1/models 端点、引擎指纹、延迟与 30 天存活率，生成可复现的评分榜单，覆盖全球及中国市场约 187 个网关。收录对象包括中转站、自托管方案（One API/NewAPI/LiteLLM）与推理服务商，附分类索引、深度评测计划、黑名单举报机制与基准测试脚本。README 未给出本产品的安装命令，使用方式为访问榜单或克隆仓库查看 data/ 与 scripts/ 数据。评分仅反映可达性与稳定性，不担保商家偿付能力。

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

- 每日自动探测 /v1/models 端点，区分真实 API 与营销页
- 187 个网关的评分榜单，公式公开于 generate_leaderboard.py
- 双语文档，覆盖西方与中国市场，含支付宝/微信付款分类
- 黑名单机制：两次独立举报加 14 天响应期收录

## 适用场景

- 为中国用户筛选支持微信/支付宝付款的 Claude/GPT 中转 API
- 查找自托管的 One API/NewAPI 网关方案
- 核验某个 API 网关是否真的提供 /v1/models 端点
- 提交网关举报或新增收录条目

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L18: We don't just list gateways — **we probe every one of them daily** for a real OpenAI-compatible `/v1/models` endpoi
> L66: **Total: 187 gateways** · 🔌 **89 with confirmed `/v1/models` endpoint** · 🟢 121 Verified · 🟡 4 Probable · 🧰 4 OSS ·
> L141: We combine: reachability (HTTP 2xx), confirmed `/v1/models` endpoint, real-model count, model-keyword density on t

## 星数曲线

```mermaid
xychart-beta
    title "Claws-ZH/awesome-ai-api 星数(近 13 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-24", "2026-12-26"]
    y-axis "stars" 98 --> 110
    line [99, 100, 102, 103, 104, 103, 106, 107, 108, 107, 108, 109, 109]
```

2026-11-27 99 → 2026-12-26 109（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `ed651406cc4e` · [字段定义](../../DATASET.md)*
