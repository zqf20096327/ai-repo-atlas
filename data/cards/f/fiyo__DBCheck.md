# fiyo/DBCheck

⭐ 194 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/fiyo/DBCheck) · [官网](https://raccoonx.cn) · 个人维护 · 中文 README

**面向 DBA/运维的多数据库巡检与智能诊断平台**

RaccoonX（原名 DBCheck）是一个开源跨平台数据库巡检与运维平台，支持 22 种数据库与 839 条巡检规则，通过采集元数据、配置、性能与安全信息按规则评估，自动生成 Word 巡检报告。AI 部分包括本地 Ollama 或云端 API 的辅助诊断、巡检问答、RAG 知识库与多专家协同诊断。提供 Web UI、CLI 与 MCP Server（12 个工具），面向 DBA、数据库工程师、DevOps 与基础设施团队。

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

- 支持 22 种数据库类型、839 条巡检规则，自动生成 Word 报告
- AI 诊断支持本地 Ollama 或兼容云 API，并带 RAG 运维知识库
- MCP Server 暴露 12 个工具（9 只读 + 3 写需审批）供 Claude、Cursor 等客户端调用
- Docker 镜像多架构（amd64/arm64），适配麒麟/鲲鹏/飞腾国产服务器

## 适用场景

- 对 MySQL/Oracle/达梦等生产数据库做定期巡检并出报告
- 慢 SQL、锁等待、索引健康与配置基线的诊断分析
- 通过自然语言对话查询巡检系统并获取 AI 辅助诊断
- 信创环境下的合规评分与国产数据库适配巡检

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L7: > **RaccoonX** is an open-source, cross-platform database inspection and operations platform designed for DBAs, data
> L126: |🤖 AI Diagnostics|Local Ollama or compatible cloud APIs for AI-assisted analysis|
> L128: |🧰 MCP Server|Exposes 12 tools (9 read-only + 3 approval-gated writes) to Claude, Cursor and other MCP clients|

## 星数曲线

```mermaid
xychart-beta
    title "fiyo/DBCheck 星数(近 8 点)"
    x-axis ["2026-11-22", "2026-12-02", "2026-12-03", "2026-12-10", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-21"]
    y-axis "stars" 184 --> 195
    line [185, 186, 187, 188, 189, 191, 194, 194]
```

2026-11-22 185 → 2026-12-21 194（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `83c5b3ac1e5a` · [字段定义](../../DATASET.md)*
