# XieWxx/maxhub-api-skills

⭐ 76 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/XieWxx/maxhub-api-skills) · [官网](https://www.aconfig.cn) · 个人维护 · 中文 README

**让 AI Agent 查询小红书、抖音等 19 个平台数据的技能集**

一套遵循 Agent Skills / MCP 标准的数据查询技能集，含 19 个 Skill、866 个端点，覆盖小红书、抖音、B站、TikTok、YouTube、微博、知乎、LinkedIn 等平台，可查视频、笔记、用户、评论、商品等结构化数据。通过统一的 MAXHUB_API_KEY 经第三方数据服务（MaxHub API）访问，未获平台官方授权；仓库提供数据使用政策、合规清单，并已移除高风险端点。需 Python 3.9+ 与 PyYAML 做本地校验，额度计费按官网说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 19 个 Skill 覆盖国内外 19 个平台，共 866 个端点
- 一套 MAXHUB_API_KEY 打通所有平台
- 遵循 Agent Skills 标准，支持 MCP 与 HTTP 直连两种接入方式
- 内置合规门控文件（COMPLIANCE_GATE.md、risk_rules.yaml）与查询前确认机制

## 适用场景

- 让 Agent 用自然语言查小红书笔记、用户、商品数据做选品调研
- 通过抖音/B站/TikTok 热榜与评论做内容选题
- 对比多平台公开数据做竞品分析与运营复盘

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L9:  让 AI Agent 轻松接入 19 个主流平台数据 - 一行指令，数据直达
> L25: |🧠 **AI 原生**|遵循 Agent Skills 标准，渐进式加载，语义路由|
> L182: MaxHub Skills 是一套让 AI Agent 直接查询主流平台公开数据的技能集，覆盖小红书、抖音、TikTok、B站、微博、知乎、YouTube、Instagram 等平台。装好技能并配置 API Key 后，用自然语

## 星数曲线

```mermaid
xychart-beta
    title "XieWxx/maxhub-api-skills 星数(近 9 点)"
    x-axis ["2026-11-25", "2026-11-28", "2026-11-30", "2026-12-04", "2026-12-10", "2026-12-13", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 67 --> 77
    line [68, 69, 70, 71, 72, 73, 75, 76, 76]
```

2026-11-25 68 → 2026-12-24 76（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `b89987564dc4` · [字段定义](../../DATASET.md)*
