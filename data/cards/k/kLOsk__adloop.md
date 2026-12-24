# kLOsk/adloop

⭐ 319 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/kLOsk/adloop) · [官网](https://getadloop.com) · 组织维护

**开源广告投放 MCP server：让 Claude/ChatGPT 管理广告，变更先预览再批准**

以 MCP server 形式接入 Claude、ChatGPT、Cursor 等 AI 客户端，提供 Google Ads、Microsoft Advertising、Reddit Ads 的读取与写入工具，并支持 GA4、Search Console、Tag Manager 报告。所有变更默认先生成预览与测试运行，需用户点击批准卡片才生效，新建广告与广告系列默认暂停，预算设上限且全部操作留日志。提供托管云版（免费计划）与自托管（pip 安装、MIT 许可）两种方式。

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

- 所有变更先预览、测试运行、用户批准后才生效
- 跨 Google Ads、GA4 与代码库事件的关联诊断（GDPR 同意缺口 vs 跟踪损坏）
- 支持 Google/Microsoft/Reddit 广告管理与 LinkedIn 报告
- 云托管版与自托管版工具集与安全模型相同

## 适用场景

- 在 IDE 对话中排查转化率下降原因
- 通过自然语言撰写并投放搜索广告
- 审计代码库事件与 GA4/GTM 标记的一致性
- 跨广告平台生成并排报告

## 场景标签

`数据分析` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **The free, open-source Google Ads MCP server. Let your AI run your ads; you approve every change.**
> L25: **Nothing changes without you.** Every change is a preview first, a test run by default, then your approval; in Cla

## 星数曲线

```mermaid
xychart-beta
    title "kLOsk/adloop 星数(近 11 点)"
    x-axis ["2026-11-25", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-24"]
    y-axis "stars" 303 --> 320
    line [304, 306, 307, 308, 309, 311, 313, 314, 316, 317, 319]
```

2026-11-25 304 → 2026-12-24 319（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `af8673c2f10c` · [字段定义](../../DATASET.md)*
