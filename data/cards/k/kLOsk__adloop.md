# kLOsk/adloop

⭐ 316 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/kLOsk/adloop) · [官网](https://getadloop.com) · 个人维护

**面向 Claude/ChatGPT/Cursor 的 Google Ads MCP 服务器，改动先预览**

一个 MCP 服务器，为 AI 客户端提供对 Google Ads、Microsoft Advertising、Reddit Ads 的读写访问与 GA4 读取访问（LinkedIn Ads 为只读），并在每次变更前生成预览、需用户确认后才生效，新广告与广告系列默认暂停。工具覆盖广告系列/关键词/搜索词报表、受众与品牌列表、GTM 标签三方审计、GDPR 同意差距识别与 GAQL 任意查询。提供云端托管版（免费套餐）与自托管版两种形态。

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

- 每次变更先预览，仅用户点击 Apply 才改动账户，AI 无法替点
- Ads 点击、GA4 会话与转化事件交叉核对，区分 GDPR 同意拒绝与跟踪故障
- 约 50 个工具覆盖报表读取、负关键词、PMax、受众、品牌列表与 GAQL 查询
- 云端版两步连接即用；自托管版数据不离开本机

## 适用场景

- 转化率下降时在 IDE 对话中排查是否 GDPR 同意或跟踪代码问题
- 从搜索词报表直接对话式添加否定关键词
- 用自然语言起草响应式搜索广告并经确认后上线
- 审计代码库事件、GTM 容器与 GA4 之间的标签覆盖缺口

## 场景标签

`数据分析` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L16: An MCP server that gives your AI assistant read + write access to Google Ads, Microsoft Advertising, Reddit Ads and
> L18: **☁️ Skip the setup — use AdLoop Cloud (free plan, no card)** &nbsp;·&nbsp; or self-host: `pip install adloop`

## 星数曲线

```mermaid
xychart-beta
    title "kLOsk/adloop 星数(近 10 点)"
    x-axis ["2026-11-18", "2026-11-22", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 302 --> 315
    line [303, 304, 306, 307, 308, 309, 311, 313, 314, 314]
```

2026-11-18 303 → 2026-12-17 314（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `4d10fa322b78` · [字段定义](../../DATASET.md)*
