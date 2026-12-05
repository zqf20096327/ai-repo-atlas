# fiyo/DBCheck

⭐ 187 · Python · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/fiyo/DBCheck) · [官网](https://raccoonx.cn) · 个人维护 · 中文 README

**DBA 与运维团队的数据库巡检与运维平台**

面向 DBA、数据库工程师、DevOps 与基础设施团队的跨平台数据库巡检与运维平台（前身为 DBCheck）。核心机制为配置驱动的巡检引擎：连接数据库采集元数据、配置、性能、资源与安全信息，按 839 条规则评估并生成 Word 巡检报告。支持 22 种数据库与数据系统，提供数据源管理、慢查询与锁诊断、索引健康、配置基线、定时巡检、MCP Server、工作流编排及信创合规评分。AI 部分包括基于本地 Ollama 或云 API 的辅助诊断、巡检对话与 RAG 知识库。提供 Docker 镜像、Linux 二进制与源码三种运行方式。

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

- 支持 22 种数据库类型与 839 条巡检规则，自动生成 Word 报告
- AI 诊断支持本地 Ollama 或兼容云 API，含 RAG 运维知识库
- MCP Server 暴露 12 个工具（9 只读 + 3 审批写）供 Claude、Cursor 等客户端调用
- 多架构 Docker 镜像（amd64/arm64）支持麒麟 ARM64 服务器部署

## 适用场景

- 对生产环境的多种数据库定期自动巡检并生成报告
- 通过慢查询、锁与索引分析定位数据库性能问题
- 上传运维文档构建 RAG 知识库辅助 AI 诊断
- 信创环境下的国产数据库合规评分与替代清单管理

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L7: > **RaccoonX** is an open-source, cross-platform database inspection and operations platform designed for DBAs, data
> L115: |🤖 AI Diagnostics|Local Ollama or compatible cloud APIs for AI-assisted analysis|
> L130: |🛡️ Xinchuang Compliance|Compliance scoring by DB type with replacement checklist and mapping|

## 星数曲线

```mermaid
xychart-beta
    title "fiyo/DBCheck 星数(近 8 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-19", "2026-12-02", "2026-12-03", "2026-12-05"]
    y-axis "stars" 179 --> 188
    line [181, 180, 181, 183, 185, 186, 187, 187]
```

2026-11-02 181 → 2026-12-05 187（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `b4ef3e61b431` · [字段定义](../../DATASET.md)*
