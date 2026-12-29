# axonops/cqlai

⭐ 17 · Go · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/axonops/cqlai) · [官网](https://axonops.com) · 组织维护

**Cassandra DBA 与开发者的 AI 增强型 CQL 终端 Shell**

Go 编写的 Apache Cassandra 交互式 CQL 终端，作为 cqlsh 的单一静态二进制替代，编译后无外部依赖，提供 Linux/macOS/Windows 多平台二进制。核心功能覆盖全部 CQL 操作、meta 命令、COPY CSV/Parquet 导入导出、SSL/TLS、批量脚本模式、全屏终端 UI、schema 浏览器与命名连接管理。AI 为可选项：自然语言生成 CQL、查询 trace 分析、schema 审查，支持 OpenAI/Anthropic/Gemini/Ollama/OpenRouter，需 API key 配置；另内置 MCP 服务器供 AI 助手以只读方式访问集群，变更仅提议不直接执行。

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

- 可选 AI 功能：自然语言生成 CQL、trace 分析、schema 审查（OpenAI/Anthropic/Gemini/Ollama/OpenRouter）
- 内置 MCP 服务器（cqlai mcp），AI 助手只读访问，变更仅提议待确认并记录审计日志
- 单一静态二进制，无外部依赖，兼容 cqlsh 位置参数
- COPY TO/FROM 支持 CSV 与 Parquet，含 schema 推断与分区数据集

## 适用场景

- 日常执行与调试 CQL 查询并管理 Cassandra 集群 schema
- 用自然语言生成 CQL 语句并在执行前预览确认
- 通过 MCP 让 Claude Code 等助手在权限控制下读取集群
- 批量模式导出表数据为 CSV/Parquet 做分析流转

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L11: **CQLAI** is a fast, portable interactive terminal for Cassandra (CQL), built in Go. It provides a modern, user-fri
> L13: **AI features are completely optional** - CQLAI works perfectly as a standalone CQL shell without any AI configurat
> L92: - **Optional AI:**

## 星数曲线

```mermaid
xychart-beta
    title "axonops/cqlai 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-10", "2026-12-29"]
    y-axis "stars" 16 --> 19
    line [18, 17, 17]
```

2026-11-30 18 → 2026-12-29 17（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `8616cea8ef28` · [字段定义](../../DATASET.md)*
