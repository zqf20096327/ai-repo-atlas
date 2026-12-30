# kLOsk/adloop

⭐ 322 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/kLOsk/adloop) · [官网](https://getadloop.com) · 个人维护

**Google Ads 的 MCP 服务器：让 AI 管理/查询广告，改动需人工批准**

开源的 Google Ads MCP 服务器，可从 Claude、ChatGPT、Cursor 等 AI 客户端操作 Google Ads、Microsoft Advertising、Reddit Ads 并报告 LinkedIn Ads 数据，另接入 GA4、Search Console、Tag Manager。提供诊断、读取类工具（账户、广告/关键词/搜索词、PMax、受众、品牌列表等）。安全机制：每项改动先以预览呈现、默认试运行，需用户点击批准卡才生效，新广告与系列默认暂停创建。支持云托管版（免费档）与自托管（pip 安装，需自建 Google Cloud 项目），MIT 许可。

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

- 每个改动先预览、默认试运行，需用户点击批准卡才应用到账户
- 将广告点击、GA4 会话与代码库中的转化事件交叉关联，区分 GDPR 同意缺口与追踪故障
- 覆盖诊断、GA4、Ads 读取等数十个 MCP 工具，含 PMax、受众、品牌列表
- 提供 AdLoop Cloud 托管版与自托管两种运行方式，MIT 许可

## 适用场景

- 在 IDE 对话中读取搜索词报告并添加否定关键词以减少无效花费
- 诊断转化率下降的原因（GDPR 同意、追踪损坏或落地页问题）
- 通过自然语言起草响应式搜索广告、创建系列与关键词
- 交叉审计代码库事件、GTM 容器与 GA4 实际收到的事件是否一致

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: **The free, open-source Google Ads MCP server. Let your AI run your ads; you approve every change.**
> L14: kLOsk/adloop MCP server
> L43: |**Works with**|claude.ai, ChatGPT, Claude Code, Cursor, Gemini|Claude Code, Cursor, Claude Desktop, any local MCP 

## 星数曲线

```mermaid
xychart-beta
    title "kLOsk/adloop 星数(近 15 点)"
    x-axis ["2026-12-01", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 303 --> 323
    line [304, 306, 307, 308, 309, 311, 313, 314, 316, 317, 319, 320, 321, 322, 322]
```

2026-12-01 304 → 2026-12-30 322（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `0c30386b281e` · [字段定义](../../DATASET.md)*
