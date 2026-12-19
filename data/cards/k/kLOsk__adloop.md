# kLOsk/adloop

⭐ 316 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/kLOsk/adloop) · [官网](https://getadloop.com) · 个人维护

**让 Claude/ChatGPT/Cursor 通过 MCP 管理广告账户的工具**

开源的 Google Ads MCP 服务器，支持从 Claude、ChatGPT、Cursor 或 Claude Code 管理与查询 Google Ads、Microsoft Advertising、Reddit Ads，并报告 LinkedIn Ads 数据。提供 GA4 报告、搜索词分析、负面关键词添加、广告草稿创建等约 50 个工具，与 GA4、Search Console、Tag Manager 数据交叉核对。核心安全机制：所有变更先预览、默认测试运行、需用户批准卡片点击才生效；新广告与系列默认暂停；预算上限与操作日志。提供云托管版（免费套餐）与自托管（pip install）两种方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 所有变更先预览、默认测试运行，需用户批准才应用
- 交叉核对 Ads 点击、GA4 会话与代码库跟踪代码，区分 GDPR 同意缺口与跟踪故障
- 支持 Google Ads、Microsoft Advertising、Reddit Ads 多平台报告
- 云托管版与自托管版运行同一套工具与安全模型

## 适用场景

- 通过对话排查转化率下降原因（GDPR 同意/跟踪损坏/落地页问题）
- 从搜索词报告中找出无效流量并添加否定关键词
- 用自然语言起草响应式搜索广告并创建默认暂停的系列
- 核对代码库事件与 GA4 实际接收事件的匹配情况

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: **The free, open-source Google Ads MCP server. Let your AI run your ads; you approve every change.**
> L5: Manage Google Ads, Microsoft Advertising and Reddit Ads, and report on LinkedIn Ads, from Claude, ChatGPT, Cursor or

## 星数曲线

```mermaid
xychart-beta
    title "kLOsk/adloop 星数(近 11 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 302 --> 317
    line [303, 304, 306, 307, 308, 309, 311, 313, 314, 316, 316]
```

2026-11-20 303 → 2026-12-19 316（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `12bd75944c8b` · [字段定义](../../DATASET.md)*
