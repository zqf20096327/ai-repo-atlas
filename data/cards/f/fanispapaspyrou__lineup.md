# fanispapaspyrou/lineup

⭐ 3 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/fanispapaspyrou/lineup) · [官网](https://www.meetlineup.app) · 个人维护

**为学生与开发者每日筛选并个性化评分科技活动机会的 PWA**

可安装的 PWA：每日定时任务从 Devpost、MLH、Luma 等来源抓取技术机会（黑客松、fellowship、会议、meetup），经规则过滤后由 Claude 提取带证据引用的事实，再按个人档案的四项 rubric 生成 0–10 分与一句"Why it fits you"，未确认信息标记 unverified。技术栈为 React 19 + Supabase + Vercel，LLM 调用设预算上限；本地可无密钥以 replay 模式运行，亦可 npm 部署上线。许可证未授予，源码仅公开阅读。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每日抓取多来源活动，Claude 提取带证据引用的事实并缓存
- 按个人档案生成 0–10 分与评分理由拆解
- replay 离线模式以确定性 fake 替代全部外部服务，无需任何密钥
- 按次/按人/按月的 LLM 预算上限机制

## 适用场景

- 为学生筛选符合资格与兴趣的黑客松与 fellowship
- 粘贴活动链接即时抓取并评分
- 跟踪 3 个自有页面或 RSS 日历的报名截止
- 接收 8 分以上匹配的每日/每周邮件摘要

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L24: - **Scout once, for everyone.** Every morning a scheduled job pulls tech opportunities from curated sources (Devpos
> L25: - **Score per person.** Each event gets a 0–10 score for _you_, built from four rubric parts: your topic fit, the e
> L84: |AI|Claude Haiku 5.5 with structured outputs for extraction and scoring. Sonnet 5.5 is an escalation for weak criti

## 星数曲线

```mermaid
xychart-beta
    title "fanispapaspyrou/lineup 星数(近 2 点)"
    x-axis ["2026-12-14", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-14 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `bbcb30204da9` · [字段定义](../../DATASET.md)*
