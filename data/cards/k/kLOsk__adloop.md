# kLOsk/adloop

⭐ 316 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/kLOsk/adloop) · [官网](https://getadloop.com) · 个人维护

**Google Ads 的 MCP server：让 AI 管理广告，改动需人工批准**

开源的 Google Ads MCP server，可从 Claude、ChatGPT、Cursor、Claude Code 等客户端管理 Google Ads、Microsoft Advertising、Reddit Ads 并对 LinkedIn Ads 出报告，同时读取 GA4、Search Console、Tag Manager、Merchant Center 数据。关键机制：每次修改先预览并默认测试运行，仅在用户点击批准卡后生效，新广告与 campaigns 默认暂停创建，预算有上限且操作全部留日志。提供 AdLoop Cloud 托管版与 pip 自托管两种形态，自托管需自建 Google Cloud 项目并运行 adloop init，MIT 许可，要求 Python 3.11+。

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

- 改动预览→测试运行→人工批准的安全模型，预算上限与操作日志
- 跨源诊断：关联 Ads 点击、GA4 会话与代码库埋点，区分 GDPR 同意缺口与追踪故障
- 覆盖 Ads 读取/GA4 读取等数十个工具，含任意 GAQL 查询
- Cloud 托管版（欧盟服务器、含 DPA）与本地自托管双形态

## 适用场景

- 用自然语言在 IDE 里排查转化率下降是追踪坏了还是 GDPR 同意缺口
- 从搜索词报告找出无效花费并批量添加否定关键词
- 审计代码库事件、GTM 容器与 GA4 实际接收事件的三方一致性
- 起草响应式搜索广告并创建默认暂停的 campaign

## 场景标签

 · 领域:营销/广告管理工具

## 证据(README 行号)

> L5: Manage Google Ads, Microsoft Advertising and Reddit Ads, and report on LinkedIn Ads, from Claude, ChatGPT, Cursor or
> L25: **Nothing changes without you.** Every change is a preview first, a test run by default, then your approval; in Cla
> L76: > **Quick start:** `pip install adloop` or `git clone https://github.com/kLOsk/adloop.git && cd adloop && uv sync &

## 星数曲线

```mermaid
xychart-beta
    title "kLOsk/adloop 星数(近 11 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-20"]
    y-axis "stars" 302 --> 317
    line [303, 304, 306, 307, 308, 309, 311, 313, 314, 316, 316]
```

2026-11-21 303 → 2026-12-20 316（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `1db3c0942274` · [字段定义](../../DATASET.md)*
