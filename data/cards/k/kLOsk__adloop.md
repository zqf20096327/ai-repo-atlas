# kLOsk/adloop

⭐ 313 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/kLOsk/adloop) · [官网](https://getadloop.com) · 个人维护

**给 AI 客户端提供 Google Ads 等广告平台读写访问的 MCP server**

一个 MCP server，为 Claude、ChatGPT、Cursor 等 AI 客户端提供对 Google Ads、Microsoft Advertising、Reddit Ads 与 GA4 的读写访问，并提供 Google Tag Manager 容器读取。提供诊断、GA4 报表、广告系列/关键词/受众/品牌列表等数十个工具；所有写入变更先展示预览，需用户显式确认才生效，新广告与系列默认暂停。提供 AdLoop Cloud 托管版（免费计划）与自托管（MIT，pip 安装，需自有 Google Cloud 项目）两种形态，支持 GDPR 同意场景的数据缺口识别。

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

- 约 50 个工具覆盖 Ads/GA4/GTM 读取、诊断与写入
- 每次变更先预览，用户点击 Apply 才修改账户，AI 无法代按
- Ads 点击、GA4 会话与转化事件的交叉关联查询
- 识别 GDPR 同意拒绝与跟踪故障的区别

## 适用场景

- 在 IDE 对话中排查转化率下降原因
- 从搜索词报表添加否定关键词
- 核对代码库事件与 GA4 实际接收事件的一致性
- 审计 GTM 标签覆盖与页面转化缺口

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L16: An MCP server that gives your AI assistant read + write access to Google Ads, Microsoft Advertising, Reddit Ads and
> L36: |**Works with**|claude.ai, ChatGPT, Claude Code, Cursor, Gemini|Claude Code, Cursor, Claude Desktop, any local MCP 

## 星数曲线

```mermaid
xychart-beta
    title "kLOsk/adloop 星数(近 9 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-22", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14"]
    y-axis "stars" 301 --> 314
    line [302, 303, 304, 306, 307, 308, 309, 311, 313]
```

2026-11-15 302 → 2026-12-14 313（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `cdd913c2747d` · [字段定义](../../DATASET.md)*
