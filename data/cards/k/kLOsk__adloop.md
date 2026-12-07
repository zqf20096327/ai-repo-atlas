# kLOsk/adloop

⭐ 307 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/kLOsk/adloop) · [官网](https://getadloop.com) · 个人维护

**让 AI 客户端读写 Google Ads 等广告平台的 MCP 服务器**

一个 MCP 服务器，为 Claude、ChatGPT、Cursor 等 AI 客户端提供 Google Ads、Microsoft Advertising、Reddit Ads、GA4 与 Google Tag Manager 的读写访问。工具覆盖诊断、GA4 报表、广告活动/关键词/受众/品牌列表查询与 GAQL 自定义查询；所有写操作先展示预览，需用户显式确认才生效，新广告与活动默认暂停。提供 AdLoop Cloud 托管版（免费计划）与自托管两种形态，自托管需自有 Google Cloud 项目并执行 adloop init。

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

- 写操作预览+用户确认的护栏机制，AI 无法直接上线变更
- 跨源关联查询：Ads 点击、GA4 会话与转化事件合并在一次查询中
- 读取 Google Tag Manager 容器并与代码库事件、GA4 事件做三方核对
- GDPR 同意感知：不将欧盟 cookie 拒绝误判为跟踪损坏

## 适用场景

- 在 IDE 对话中排查转化率下降是同意拒绝、跟踪损坏还是落地页问题
- 从搜索词报告添加否定关键词而无需切换广告后台
- 用自然语言起草响应式搜索广告与创建活动
- 核对代码库埋点事件与 GA4 实际接收事件的差异

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L16: An MCP server that gives your AI assistant read + write access to Google Ads, Microsoft Advertising, Reddit Ads and
> L18: **☁️ Skip the setup — use AdLoop Cloud (free plan, no card)** &nbsp;·&nbsp; or self-host: `pip install adloop`
> L69: > **Quick start:** `pip install adloop` or `git clone https://github.com/kLOsk/adloop.git && cd adloop && uv sync &

## 星数曲线

```mermaid
xychart-beta
    title "kLOsk/adloop 星数(近 12 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-22", "2026-12-04", "2026-12-05", "2026-12-07"]
    y-axis "stars" 285 --> 309
    line [287, 297, 298, 299, 300, 301, 302, 303, 304, 306, 307, 307]
```

2026-11-07 287 → 2026-12-07 307（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `6a613f6ff481` · [字段定义](../../DATASET.md)*
