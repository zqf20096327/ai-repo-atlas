# AltoRank/altorank

⭐ 25 · TypeScript · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/AltoRank/altorank) · [官网](https://altorank.co) · 组织维护

**自托管 AI SEO 内容引擎：研究关键词并产出可核查文章**

面向内容营销者的开源自托管应用（AGPL-3.0，另有托管版）：输入关键词后执行研究→草稿→评分→事实核查流程，核查环节会到引用页面核对数字、标记无来源内容。发布设有单一门控：每篇文章须由具名成员手动批准，或由其设置的自批规则（含 24h 暂扣窗口与更严检查）批准；MCP 工具与 Agent API 均无批准/删除/发布的调用。支持 35 个语言区、13 个 CMS 适配器（尚未端到端验证）、排名追踪与 Search Console/Bing 同步；AI 可见性追踪已构建但未启用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 关键词研究→草稿→评分→事实核查的文章生成流水线
- 发布门控：批准须由具名成员手动或经其规则产生，Agent 无批准权限
- 13 个 CMS 适配器（10 个平台）与 Markdown/HTML 导出
- MCP 服务器（stdio 与 HTTP 端点）+ Agent API + 技能文件

## 适用场景

- 为关键词批量生成经过事实核查并留有审批记录的文章
- 团队按规则自动放行草稿，但保留暂扣与人工把关入口
- 通过 MCP 把 SEO 内容引擎接入 Claude Code/ChatGPT 等客户端
- 追踪已发布文章的收录与排名并同步 Search Console 数据

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: **An open-source alternative to Outrank and Jasper.** AltoRank researches a
> L96: |Article generation|research → draft → score → fact-check|
> L78: What cannot write an approval: an agent. **No MCP tool or agent API call

## 星数曲线

```mermaid
xychart-beta
    title "AltoRank/altorank 星数(近 10 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2027-01-02"]
    y-axis "stars" 11 --> 26
    line [12, 17, 18, 19, 20, 21, 22, 23, 25, 25]
```

2026-12-13 12 → 2027-01-02 25（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `0c7a7111820b` · [字段定义](../../DATASET.md)*
