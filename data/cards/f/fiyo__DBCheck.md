# fiyo/DBCheck

⭐ 197 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/fiyo/DBCheck) · [官网](https://raccoonx.cn) · 个人维护 · 中文 README

**面向 DBA/运维团队的数据库巡检与 AI 辅助诊断平台**

开源跨平台数据库巡检与运维平台，面向 DBA、数据库工程师、DevOps 与基础设施团队。将原本手工执行的巡检 SQL、系统资源检查、慢 SQL 分析和巡检报告编写整合到统一平台：支持 22 种数据库与 839 条巡检规则，提供数据源管理、慢查询与锁诊断、索引健康、配置基线、定时巡检与 Word 报告生成。AI 侧支持本地 Ollama 或兼容云 API 辅助分析、自然语言巡检问答、可上传运维文档的 RAG 知识库，并通过 MCP Server 向 Claude、Cursor 等客户端提供 12 个工具。推荐 Docker Compose 部署，另有 docker run 与二进制包方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 22 种数据库与 839 条巡检规则，自动生成 Word 报告
- AI 辅助诊断支持本地 Ollama 或兼容云 API
- MCP Server 提供 12 个工具（9 只读 + 3 审批写入）供 Claude/Cursor 等 MCP 客户端调用
- 含信创合规评分、多语言 UI（9 种）与数字孪生监控视图

## 适用场景

- 替代手工执行巡检 SQL 脚本和汇总截图的巡检流程
- 对达梦、人大金仓、OceanBase 等国产数据库做信创合规评估
- 用自然语言与巡检系统交互并获得慢 SQL 的 AI 辅助分析
- 通过 MCP 客户端接入巡检工具做只读检查与受审批写入

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L7: > **RaccoonX** is an open-source, cross-platform database inspection and operations platform designed for DBAs, data
> L126: |🤖 AI Diagnostics|Local Ollama or compatible cloud APIs for AI-assisted analysis|
> L128: |🧰 MCP Server|Exposes 12 tools (9 read-only + 3 approval-gated writes) to Claude, Cursor and other MCP clients|
> L133: |📚 RAG Knowledge Base|Upload operational documentation for AI-assisted diagnosis|

## 星数曲线

```mermaid
xychart-beta
    title "fiyo/DBCheck 星数(近 10 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-10", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-26", "2026-12-30", "2026-12-31"]
    y-axis "stars" 185 --> 198
    line [186, 187, 188, 189, 191, 194, 195, 196, 197, 197]
```

2026-12-02 186 → 2026-12-31 197（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `e28330988923` · [字段定义](../../DATASET.md)*
