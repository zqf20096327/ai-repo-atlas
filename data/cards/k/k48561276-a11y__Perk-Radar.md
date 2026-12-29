# k48561276-a11y/Perk-Radar

⭐ 17 · JavaScript · GPL-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/k48561276-a11y/Perk-Radar) · [官网](https://k48561276-a11y.github.io/Perk-Radar/) · 个人维护 · 中文 README

**面向开发者与学生的 AI 免费额度与优惠追踪看板**

汇总免费 API 额度、学生优惠、订阅折扣与开发者福利的追踪工具：从 OpenRouter、Kilo Gateway、Vercel AI Gateway 等来源抓取免费模型目录，与各厂商公告比对，逐条附申请入口、条款链接与核对日期；提供到期提醒（最后 48 小时触发）、地区筛选、二维码分享卡与离线快照导出。本地服务每小时扫描，通知支持邮箱、Webhook、企业微信群机器人，需自建并保持进程运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `viral` | GPL-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 抓取 OpenRouter/Kilo/Vercel 免费模型目录并做零价核对与差异比较
- 到期提醒：最后 48 小时合并提醒、重新上架提醒、失败重试（.state 持久化）
- 支持 Vercel/Docker/Pages 部署与纯离线 HTML 快照
- 邮箱/Webhook/企业微信机器人推送，默认仅终端记录

## 适用场景

- 查找并跟踪可申请的免费大模型推理额度
- 管理学生优惠与编程助手试用的截止时间和自动续费风险
- 离线浏览福利清单并生成二维码分享给他人

## 场景标签

 · 领域:开发者工具/信息聚合

## 证据(README 行号)

> L81: - **福利看板**展示逐项核对的活动和从 OpenRouter、Kilo Gateway、Vercel AI Gateway 获取的免费模型入口。点击一行查看来源和核对日期。默认北京时间，可切换时区。只公布日期的活动按当日结束处
> L83: - **监控来源**显示抓取结果与新增待核实公告。订阅源有 OpenAI、Google Gemini、GitHub Changelog、Vercel、Anthropic、Qoder 和千问办公。按公告标题筛选，可能漏报或误报。只保

## 星数曲线

```mermaid
xychart-beta
    title "k48561276-a11y/Perk-Radar 星数(近 3 点)"
    x-axis ["2026-12-20", "2026-12-23", "2026-12-29"]
    y-axis "stars" 16 --> 25
    line [24, 17, 17]
```

2026-12-20 24 → 2026-12-29 17（-7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `1e36139318f8` · [字段定义](../../DATASET.md)*
