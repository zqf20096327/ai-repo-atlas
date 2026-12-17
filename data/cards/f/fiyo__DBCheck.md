# fiyo/DBCheck

⭐ 191 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/fiyo/DBCheck) · [官网](https://raccoonx.cn) · 组织维护 · 中文 README

**给 DBA/运维团队的数据库巡检与运维平台，含 AI 辅助诊断**

开源跨平台数据库巡检与运维平台（前身为 DBCheck），覆盖 22 种数据库与 839 条巡检规则，提供数据源管理、慢查询分析、锁诊断、索引健康、配置基线、历史趋势、定时任务与 Word 巡检报告等功能。AI 部分包括 AI 辅助诊断与巡检对话（本地 Ollama 或兼容云 API）、RAG 知识库、多专家协同诊断中心，并通过 MCP Server 向 Claude、Cursor 等 MCP 客户端暴露 12 个工具。支持 Docker、Linux 二进制与源码部署，含信创合规评分与麒麟/ARM64 部署说明。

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

- 22 种数据库、839 条巡检规则，自动生成 Word 巡检报告
- AI 辅助诊断与巡检对话：本地 Ollama 或兼容云 API
- MCP Server 暴露 12 个工具（9 只读 + 3 审批写）供 MCP 客户端调用
- 信创支持：DM8/达梦、人大金仓等国产数据库与麒麟/ARM64 部署

## 适用场景

- 对生产环境的多种数据库做定期自动化巡检并出报告
- 用 AI 辅助分析慢 SQL、锁等待与死锁问题
- 麒麟/ARM64 国产服务器上的数据库运维部署
- 通过 MCP 客户端以自然语言查询巡检系统

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L7: > **RaccoonX** is an open-source, cross-platform database inspection and operations platform designed for DBAs, data
> L126: |🤖 AI Diagnostics|Local Ollama or compatible cloud APIs for AI-assisted analysis|
> L133: |📚 RAG Knowledge Base|Upload operational documentation for AI-assisted diagnosis|

## 星数曲线

```mermaid
xychart-beta
    title "fiyo/DBCheck 星数(近 7 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-12-02", "2026-12-03", "2026-12-10", "2026-12-15", "2026-12-17"]
    y-axis "stars" 182 --> 192
    line [183, 185, 186, 187, 188, 189, 191]
```

2026-11-18 183 → 2026-12-17 191（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `abaec8e991ed` · [字段定义](../../DATASET.md)*
