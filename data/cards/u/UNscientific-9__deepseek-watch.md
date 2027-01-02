# UNscientific-9/deepseek-watch

⭐ 5 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/UNscientific-9/deepseek-watch) · [官网](https://deepseek-watch.pages.dev) · 个人维护 · 中文 README

**面向 DeepSeek 用户的官方页面变化观测站，输出网页与 RSS**

只读监控 DeepSeek 公开页面的定时巡检工具：覆盖文档站、Chat/Platform/Harness 前端、GitHub release、模型目录、价格页，可选探测 API 指纹与余额。抓取后按规则定级，可选用 LLM 网关生成更新说明与 AI 判读；事件汇总推送到 Cloudflare Pages + D1 的只读站点，提供网页、RSS、sitemap 与可选邮件/QQ 通知。采集器仅需 Python 3.12+ 标准库，站点需 Node.js 22+。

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

- 监控文档站、网页、DSH 更新、模型目录、价格页、API 指纹、余额七类信号
- 抓取→比对→规则判级→可选 AI 终审→发布的流水线
- 输出网页、RSS、sitemap，可选邮件与 QQ 播报（NapCat/OneBot v11）
- 采集器仅用 Python 标准库，无需安装依赖

## 适用场景

- 跟进 DeepSeek 文档与模型目录的上架下架变化
- 通过 RSS 订阅官方页面的更新信号
- 配置 API Key 后监测后端部署指纹与账户余额异常

## 场景标签

 · 领域:监控/信息聚合

## 证据(README 行号)

> L5: 一个只读的 DeepSeek 变化观测站：定时巡检官方公开页面与版本信息，把变化整理成可读的中文信号，输出到网页、RSS 和可选的通知渠道。
> L40: |`pipeline/`|统一巡检流水线：抓取 → 比对 → 规则判级 → AI 终审 → 发布 → 通知（当前仍在验证）|
> L91: |`WEBWATCH_LLM_URL` / `WEBWATCH_LLM_MODEL`|可选的 OpenAI 兼容网关，用于生成更新说明|

## 星数曲线

```mermaid
xychart-beta
    title "UNscientific-9/deepseek-watch 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-27", "2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-04 3 → 2027-01-02 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `b00b052a1f99` · [字段定义](../../DATASET.md)*
