# kLOsk/adloop

⭐ 316 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/kLOsk/adloop) · [官网](https://getadloop.com) · 个人维护

**广告投放管理 MCP server：让 AI 读写 Google/Microsoft/Reddit Ads，改动需人工确认**

面向在 Claude、ChatGPT、Cursor 等客户端中管理广告账户的营销与开发者角色，提供 Google Ads、Microsoft Advertising、Reddit Ads 的读写工具与 LinkedIn Ads 报告，另接入 GA4、Search Console、Tag Manager、Merchant Center 数据。安全机制：所有变更先输出预览、默认测试运行、经审批卡确认才生效，新广告/系列默认暂停，预算有上限并记录操作日志。提供 AdLoop Cloud 托管版与自托管版（pip 安装），MIT 许可。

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

- Google/Microsoft/Reddit Ads 读写与 LinkedIn Ads 报告，附 GA4、Search Console、Tag Manager 数据交叉分析
- 每项变更先预览、默认测试运行、审批卡确认后生效，预算封顶并记录日志
- 将广告点击、GA4 会话与代码库跟踪事件关联，区分 GDPR 同意缺口与跟踪故障
- 60+ 工具覆盖账户、关键词、竞价、受众、品牌列表、PMax 素材与 GAQL 查询

## 适用场景

- 在对话中查找无效搜索词并批量添加否定关键词
- 排查转化下降是 GDPR 同意、跟踪损坏还是落地页问题
- 用自然语言起草响应式搜索广告并创建默认暂停的系列
- 审计代码库事件、GTM 容器与 GA4 接收事件的三方一致性

## 场景标签

`工作流自动化` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: **The free, open-source Google Ads MCP server. Let your AI run your ads; you approve every change.**
> L26: **Nothing changes without you.** Every change is a preview first, a test run by default, then your approval; in Cla
> L77: > **Quick start:** `pip install adloop` or `git clone https://github.com/kLOsk/adloop.git && cd adloop && uv sync &

## 星数曲线

```mermaid
xychart-beta
    title "kLOsk/adloop 星数(近 10 点)"
    x-axis ["2026-11-19", "2026-11-22", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18"]
    y-axis "stars" 302 --> 317
    line [303, 304, 306, 307, 308, 309, 311, 313, 314, 316]
```

2026-11-19 303 → 2026-12-18 316（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `fab52047be2b` · [字段定义](../../DATASET.md)*
