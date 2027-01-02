# Claws-ZH/awesome-ai-api

⭐ 112 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Claws-ZH/awesome-ai-api) · [官网](https://claws-zh.github.io/awesome-ai-api/) · 个人维护 · 中文 README

**为开发者和用户编目 200+ AI API 网关并每日探测排名**

以 awesome-list 形式维护的 AI API 网关（中转站）目录：每日定时探测每个网关的 OpenAI 兼容 /v1/models 端点，结合可达性、延迟、30 天在线率与模型数计算评分，生成排行榜与历史快照；提供 JSON 原始数据、网关收录 PR 流程、黑名单机制与基准测试脚本（scripts/benchmark.py）。面向在中国及全球市场选择 API 中转服务的开发者，覆盖双语内容；声明无付费排名，MIT 许可。评分仅反映当前可达与稳定状态，README 明确提示不担保网关偿付能力。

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

- 每日自动探测全部网关的 /v1/models 端点并生成排行榜（184 个网关，87 个确认端点）
- 评分公式公开于 scripts/generate_leaderboard.py，原始数据经 Git 历史追踪
- 收录网关黑名单与举报机制（两次独立举报+14 天响应期）
- 基准测试覆盖延迟、吞吐、在线率与计价一致性

## 适用场景

- 选一个能统一调用 Claude/GPT/Gemini 的国内中转 API
- 查某个网关是否真的有可用的 OpenAI 兼容端点
- 提交自己运营的网关进入排行榜
- 对比官方价与网关价、按支付方式筛选网关

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L1: # awesome-ai-api
> L18: We don't just list gateways — **we probe every one of them daily** for a real OpenAI-compatible `/v1/models` endpoi
> L131: A third-party service that exposes Claude, GPT, Gemini, DeepSeek, Qwen, and other frontier LLMs through a **single

## 星数曲线

```mermaid
xychart-beta
    title "Claws-ZH/awesome-ai-api 星数(近 12 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-24", "2026-12-31", "2027-01-02"]
    y-axis "stars" 101 --> 113
    line [102, 103, 104, 103, 106, 107, 108, 107, 108, 109, 112, 112]
```

2026-12-03 102 → 2027-01-02 112（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `e0eb15c6f6e1` · [字段定义](../../DATASET.md)*
