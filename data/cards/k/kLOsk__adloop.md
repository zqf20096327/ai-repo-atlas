# kLOsk/adloop

⭐ 320 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/kLOsk/adloop) · [官网](https://getadloop.com) · 组织维护

**让 Claude/ChatGPT/Cursor 通过 MCP 管理广告账户的工具服务器**

开源的 Google Ads MCP 服务器，同时支持 Microsoft Advertising、Reddit Ads，并可读取 LinkedIn Ads、GA4、Search Console、Tag Manager。提供诊断、只读报表（广告系列、关键词、搜索词、受众、PMax、Shopping 等）与变更工具（广告、关键词、预算），所有变更默认先预览、测试运行并经用户批准，新广告默认暂停，预算有上限且操作留日志。提供托管云版（免费计划）与自托管两种形态，自托管需自有 Google Cloud 项目，Python 3.11+，MIT 许可。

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

- 每次变更先预览并默认测试运行，仅在用户点击批准卡后生效
- 跨平台数据关联诊断：Ads 点击 × GA4 会话 × 代码库跟踪事件
- 感知 GDPR 同意拒绝，避免将正常同意缺口误判为跟踪故障
- 云版与自托管版提供同一套工具与安全模型

## 适用场景

- 在 IDE 对话中查找并排除浪费预算的无效搜索词
- 排查转化率下降是 GDPR 同意、跟踪故障还是落地页问题
- 用自然语言起草响应式搜索广告并创建默认暂停的系列
- 三方审计 GTM 容器、代码库事件与 GA4 事件的一致性

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: **The free, open-source Google Ads MCP server. Let your AI run your ads; you approve every change.**
> L43: |**Works with**|claude.ai, ChatGPT, Claude Code, Cursor, Gemini|Claude Code, Cursor, Claude Desktop, any local MCP 

## 星数曲线

```mermaid
xychart-beta
    title "kLOsk/adloop 星数(近 12 点)"
    x-axis ["2026-11-27", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-24", "2026-12-26"]
    y-axis "stars" 303 --> 321
    line [304, 306, 307, 308, 309, 311, 313, 314, 316, 317, 319, 320]
```

2026-11-27 304 → 2026-12-26 320（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `9100f90f0db8` · [字段定义](../../DATASET.md)*
