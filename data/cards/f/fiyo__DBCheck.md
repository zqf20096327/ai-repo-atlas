# fiyo/DBCheck

⭐ 189 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/fiyo/DBCheck) · [官网](https://raccoonx.cn) · 个人维护 · 中文 README

**面向 DBA 与运维团队的开源数据库巡检与运维平台**

RaccoonX（原名 DBCheck）是一个跨平台数据库巡检与运维平台，目标用户为 DBA、数据库工程师、DevOps 与基础设施团队。平台通过配置驱动采集数据库元数据、配置、性能与安全信息，按规则引擎评估并生成 Word 巡检报告；支持 22 种数据库、839 条巡检规则，提供慢查询分析、锁诊断、索引健康、基线比对、定时任务与多语言 UI。AI 侧通过本地 Ollama 或兼容云 API 做辅助诊断、巡检对话与 RAG 知识库，并提供 MCP Server 暴露 12 个工具给 MCP 客户端。Docker 镜像自带 JDK/JDBC，ARM64 下部分 Oracle/GBase 原生驱动不可用。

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
- AI 辅助诊断：本地 Ollama 或兼容云 API，含巡检对话与 RAG 知识库
- MCP Server 暴露 12 个工具（9 只读 + 3 需审批写入）给 Claude、Cursor 等客户端
- 多架构 Docker 镜像与 x86_64/aarch64 Linux 二进制，支持银河麒麟等国产服务器部署

## 适用场景

- 对生产环境多种数据库做统一批量巡检并输出报告
- 通过 AI 对话与知识库辅助分析慢查询与锁问题
- 在麒麟/ARM64 国产服务器上部署数据库巡检平台
- 用定时任务持续监控实例状态并推送 Email/Webhook 告警

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L7: > **RaccoonX** is an open-source, cross-platform database inspection and operations platform designed for DBAs, data
> L115: |🤖 AI Diagnostics|Local Ollama or compatible cloud APIs for AI-assisted analysis|
> L322: RaccoonX provides configuration-driven database inspection.

## 星数曲线

```mermaid
xychart-beta
    title "fiyo/DBCheck 星数(近 7 点)"
    x-axis ["2026-11-17", "2026-11-19", "2026-12-02", "2026-12-03", "2026-12-10", "2026-12-15", "2026-12-16"]
    y-axis "stars" 182 --> 190
    line [183, 185, 186, 187, 188, 189, 189]
```

2026-11-17 183 → 2026-12-16 189（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `cc80c35ab1ae` · [字段定义](../../DATASET.md)*
