# datalayer/earthdata-mcp-server

⭐ 28 · Python · BSD-3-Clause · 推送 2026-12-04 · [GitHub](https://github.com/datalayer/earthdata-mcp-server) · [官网](https://datalayer.earth) · 组织维护

**面向 MCP 客户端的 NASA Earth Data 数据检索与下载服务器**

实现 Model Context Protocol 的服务器，提供与 NASA Earth Data 交互的工具集：数据集发现、带时间与边界框过滤的 granule 检索、三种显式模式的下载工作流（manifest 预览、服务器端下载、生成 Python 脚本）。可作为独立进程经 stdio 或 streamable HTTP 运行，也可作为 reactor_mcp_server 主机上的 opt-in 工具集部署；除 download 模式需 NASA Earthdata Login 外，其余工具匿名可用。提供 pip 安装、Docker 镜像与 Claude Desktop 配置示例。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 3 个工具：数据集搜索、granule 检索、显式模式下载（manifest/download/script）
- granule 结果压缩为紧凑结构，十个约数千 token
- 可独立运行或作为 reactor_mcp_server 的 earthdata 工具集被发现
- 提供 Claude Desktop 的 Docker 配置示例

## 适用场景

- 让 MCP 客户端按关键词与时空范围查找 NASA 数据集与 granule
- 在 Jupyter 组合环境中以 script 模式把下载交给 notebook 执行
- 为海平面上升等主题生成下载分析工作流 prompt

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L10: Earthdata MCP Server is a Model Context Protocol (MCP) server implementation that provides tools to interact with N
> L12: It is built as a `reactor_mcp_server` extension, so it runs two ways:

## 星数曲线

```mermaid
xychart-beta
    title "datalayer/earthdata-mcp-server 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-10", "2026-12-26"]
    y-axis "stars" 26 --> 29
    line [27, 28, 28]
```

2026-11-27 27 → 2026-12-26 28（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `206c59cc298a` · [字段定义](../../DATASET.md)*
