# loopmark-opensource/loopmark-agent

⭐ 13 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/loopmark-opensource/loopmark-agent) · 组织维护

**开源 LangGraph 营销 Agent：社媒内容、邮件、线索、自动发布**

基于 LangGraph 的 Python CLI 营销助手，包含三个子 Agent（客诉处理、内容与发布、线索漏斗），由路由按自然语言请求分发。功能覆盖社媒帖子与内容日历生成、邮件营销（A/B 标题、drip 序列）、8 阶段线索打分管理、受众画像（品牌档案+网站分析+CRM CSV/JSON 导入），并可通过 Twitter/LinkedIn API 或 Buffer 直接或定时发布。数据以 JSON 存于本地 data/ 目录；默认关闭真实发布，需显式开启。依赖 OpenAI API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三个 ReAct 子 Agent 由路由自动分发请求
- 支持 Twitter/X、LinkedIn 直接发布及经 Buffer 的多平台定时发布
- 网站 URL 分析生成受众画像，支持 CRM CSV/JSON 导入
- 可选 FastAPI REST 接口，含速率限制与 SSRF 防护

## 适用场景

- 为多个社交平台生成并排期营销帖子
- 起草邮件营销活动与 nurture 序列
- 记录、分类并跟进客户投诉
- 导入 CRM 数据做受众画像与线索打分

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L17: A LangGraph-powered AI marketing assistant with three specialised sub-agents. You talk to it in plain English — a r
> L23: |**Complaints**|Log, classify, draft responses, escalate, and resolve customer complaints|
> L24: |**Posting**|Create social content, email campaigns, content calendars, and **automatically publish** to social pla
> L25: |**Funnel**|Manage leads, score prospects, move them through funnel stages, and plan nurture sequences|

## 星数曲线

```mermaid
xychart-beta
    title "loopmark-opensource/loopmark-agent 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-18", "2026-12-29"]
    y-axis "stars" 9 --> 14
    line [10, 12, 13, 13]
```

2026-11-30 10 → 2026-12-29 13（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `97d39cdafdf6` · [字段定义](../../DATASET.md)*
