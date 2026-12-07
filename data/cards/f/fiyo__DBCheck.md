# fiyo/DBCheck

⭐ 187 · Python · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/fiyo/DBCheck) · [官网](https://raccoonx.cn) · 个人维护 · 中文 README

**面向 DBA/运维的开源数据库巡检与运维平台，含 AI 诊断**

RaccoonX（原名 DBCheck）是跨平台数据库巡检与运维平台，面向 DBA、数据库工程师、DevOps 与基础设施团队。支持 22 种数据库、839 条巡检规则，自动生成 Word 巡检报告；提供慢查询分析、锁诊断、索引健康、配置基线、实时监控、定时任务、MCP Server（12 个工具）、多语言 UI 等功能。AI 部分：本地 Ollama 或兼容云 API 的辅助分析、自然语言巡检对话、RAG 知识库、多专家协同诊断中心。以 Docker 镜像、Linux 二进制包或源码方式运行。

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

- 支持 22 种数据库、839 条巡检规则并生成 Word 报告
- AI 诊断支持本地 Ollama 或兼容云 API，含自然语言巡检对话与 RAG 知识库
- MCP Server 暴露 12 个工具供 Claude、Cursor 等 MCP 客户端调用
- 多架构 Docker 镜像与二进制发布，覆盖 x86_64/aarch64（含麒麟/鲲鹏/飞腾）

## 适用场景

- 对生产环境多种数据库实例做批量巡检并产出报告
- 用慢查询、锁、索引与配置基线模块排查数据库问题
- 通过 MCP 客户端以自然语言调用巡检工具
- 信创环境下在麒麟/ARM64 服务器上部署数据库巡检

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L7: > **RaccoonX** is an open-source, cross-platform database inspection and operations platform designed for DBAs, data
> L115: |🤖 AI Diagnostics|Local Ollama or compatible cloud APIs for AI-assisted analysis|
> L117: |🧰 MCP Server|Exposes 12 tools (9 read-only + 3 approval-gated writes) to Claude, Cursor and other MCP clients|

## 星数曲线

```mermaid
xychart-beta
    title "fiyo/DBCheck 星数(近 7 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-19", "2026-12-02", "2026-12-03", "2026-12-07"]
    y-axis "stars" 179 --> 188
    line [180, 181, 183, 185, 186, 187, 187]
```

2026-11-07 180 → 2026-12-07 187（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `99d70f8211ca` · [字段定义](../../DATASET.md)*
