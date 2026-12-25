# ondata/istat_mcp_server

⭐ 24 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/ondata/istat_mcp_server) · [官网](https://ondata.github.io/istat_mcp_server/) · 组织维护

**通过 MCP 向 Claude 等客户端提供意大利 ISTAT 统计数据查询的服务器**

基于 Python 的 MCP 服务器，通过 ISTAT SDMX REST API 提供意大利官方统计数据访问，内置 8 个工具覆盖数据流发现、维度结构/码表查询、数据取回与缓存诊断。采用内存（cachetools）+ 磁盘（diskcache）两层缓存（数据缓存 1 个月），限速每分钟 4 次 API 调用并带指数退避重试与数据流黑名单。默认 stdio 运行，可启用 HTTP host 与 Docker/Helm 部署；需 Python >=3.11，未发布至 PyPI，仅从源码安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 个 MCP 工具覆盖发现、元数据、取数全流程
- 两层缓存（内存 + 持久磁盘）与每分钟 4 次限速重试机制
- 支持 Claude Desktop、Claude Code、Gemini CLI、VS Code、Codex CLI 等客户端配置
- 提供 HTTP 传输、Dockerfile 与 Helm chart 的网络化部署路径

## 适用场景

- 让 Claude 用自然语言查询并获取意大利人口、农业等官方统计数据
- 为分析工作流接入 ISTAT 数据流的维度过滤与码表描述
- 在服务器端以 HTTP 方式集中部署统计数据的 MCP 接入点

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L12: This Model Context Protocol (MCP) server provides Claude Desktop with access to Italian statistical data from ISTAT
> L96: This server works with any MCP-compatible client. The sections below cover the most common ones.

## 星数曲线

```mermaid
xychart-beta
    title "ondata/istat_mcp_server 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 23 --> 25
    line [24, 24]
```

2026-11-26 24 → 2026-12-25 24（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `0e0b1738f68c` · [字段定义](../../DATASET.md)*
