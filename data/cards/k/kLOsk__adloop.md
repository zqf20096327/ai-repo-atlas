# kLOsk/adloop

⭐ 322 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/kLOsk/adloop) · [官网](https://getadloop.com) · 个人维护

**Google Ads 的 MCP 服务器：让 AI 管理广告，变更需人工批准**

开源的 Google Ads MCP 服务器，支持从 Claude、ChatGPT、Cursor 或 Claude Code 读取和操作 Google Ads、Microsoft Advertising、Reddit Ads，并报告 LinkedIn Ads、GA4、Search Console、Tag Manager 等数据。核心机制是安全模型：每次变更先预览、默认测试运行、需用户点击批准卡才生效，新广告和campaign默认暂停，预算有上限且所有操作记录日志。提供云托管版（免费计划）与自托管版（pip 安装、需自有 Google Cloud 项目），MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 所有变更先预览、默认测试运行、经批准卡确认后生效
- 跨引用 Ads 点击、GA4 会话与代码库事件，区分 GDPR 同意缺口与跟踪故障
- 提供数十个 GA4 读取工具与 Google Ads 读取工具（搜索词、否定关键词、PMax、Shopping 等）
- 云托管版与自托管版运行相同工具与安全模型

## 适用场景

- 在 IDE 对话中找出浪费的广告支出并添加否定关键词
- 诊断转化率下降是 GDPR 同意、跟踪损坏还是落地页问题
- 用自然语言起草响应式搜索广告并创建默认暂停的 campaign
- 三方审计：对照代码库事件、GTM 容器与 GA4 实际接收的事件

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: **The free, open-source Google Ads MCP server. Let your AI run your ads; you approve every change.**
> L25: **Nothing changes without you.** Every change is a preview first, a test run by default, then your approval; in Cla

## 星数曲线

```mermaid
xychart-beta
    title "kLOsk/adloop 星数(近 15 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 303 --> 323
    line [304, 306, 307, 308, 309, 311, 313, 314, 316, 317, 319, 320, 321, 322, 322]
```

2026-12-02 304 → 2026-12-31 322（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `822bcd4d265a` · [字段定义](../../DATASET.md)*
