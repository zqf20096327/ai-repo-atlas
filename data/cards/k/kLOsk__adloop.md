# kLOsk/adloop

⭐ 311 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/kLOsk/adloop) · [官网](https://getadloop.com) · 个人维护

**给 AI 客户端接入 Google Ads 等广告与 GA4 数据的 MCP 服务器**

一个 MCP 服务器，让 Claude、ChatGPT、Cursor 等 AI 客户端读写 Google Ads、Microsoft Advertising、Reddit Ads 与 GA4 数据。提供诊断、GA4 报表、Ads 性能查询、搜索词/否定关键词、受众与品牌列表等工具集；所有写操作先生成预览，需用户点击确认才生效，新广告与广告系列默认暂停。提供云端托管版（免费套餐）与自托管版（pip 安装，需自有 Google Cloud 项目），MIT 许可，要求 Python 3.11+。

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

- 写操作全部先预览后确认，AI 无法代替用户点击 Apply
- Ads 点击、GA4 会话与转化事件可交叉关联查询，含 GDPR 同意拒绝情境识别
- 读取 GTM 容器，做代码库事件-GTM-GA4 三方核对
- 支持任意 GAQL 查询与 GAQL 语法参考

## 适用场景

- 排查转化率下降是否由同意拒绝、跟踪损坏或落地页问题导致
- 在 IDE 对话中搜索垃圾搜索词并添加否定关键词
- 核对代码库埋点事件与 GA4 实际接收事件的不一致
- 用自然语言起草响应式搜索广告和广告系列

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L16: An MCP server that gives your AI assistant read + write access to Google Ads, Microsoft Advertising, Reddit Ads and
> L53: - **"I need to create ads but the Google Ads UI is hostile."** Draft responsive search ads, create campaigns, add k

## 星数曲线

```mermaid
xychart-beta
    title "kLOsk/adloop 星数(近 9 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-22", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13"]
    y-axis "stars" 300 --> 312
    line [301, 302, 303, 304, 306, 307, 308, 309, 311]
```

2026-11-14 301 → 2026-12-13 311（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `6a2c1a29f3f2` · [字段定义](../../DATASET.md)*
