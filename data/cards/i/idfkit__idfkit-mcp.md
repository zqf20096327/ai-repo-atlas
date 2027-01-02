# idfkit/idfkit-mcp

⭐ 15 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/idfkit/idfkit-mcp) · [官网](https://mcp.idfkit.com/) · 组织维护

**让 AI 助手编写、校验并运行 EnergyPlus 建筑能耗模拟的 MCP 服务器**

基于 idfkit 构建的 Model Context Protocol 服务器，通过 39 个工具、10 个资源和 4 个资源模板，使 Claude Desktop、Cursor、ChatGPT 等 MCP 兼容客户端能以自然语言创建与编辑 IDF/epJSON 模型、运行 EnergyPlus 模拟并查询结果，另提供 schema 探索、文档全文搜索、气象文件下载、3D 几何查看等能力。支持 EnergyPlus 8.9–26.2 共 18 个版本；schema/编辑/校验开箱即用，运行模拟需本地安装 EnergyPlus。提供 stdio、SSE 与 Streamable HTTP 三种传输方式，支持会话状态持久化。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 11 类共 39 个 MCP 工具，覆盖建模、校验、模拟、气象与文档搜索
- 支持 EnergyPlus 8.9 至 26.2 共 18 个版本（内置 schema）
- stdio/SSE/Streamable HTTP 三种传输方式，会话状态持久化到磁盘
- 多数工具返回带输出 schema 的结构化 Pydantic 模型并附文档链接

## 适用场景

- 用自然语言从零描述建筑并生成含分区、围护结构与 HVAC 的模型
- 在对话中加载现有 IDF 文件、修改参数并校验
- 选择气象文件启动 EnergyPlus 模拟并导出时间序列结果
- 查询 EnergyPlus 对象字段定义与官方文档

## 场景标签

 · 领域:建筑节能仿真/AI 工具链

## 证据(README 行号)

> L5: An MCP server that lets an AI assistant author, validate and simulate EnergyPlus models with idfkit.
> L11: An MCP server that lets AI assistants work directly with EnergyPlus building energy models. Connect it to Claude, C
> L19: Built on idfkit, it supports **EnergyPlus 8.9 through 26.2** (18 versions with bundled schemas). Schema exploration

## 星数曲线

```mermaid
xychart-beta
    title "idfkit/idfkit-mcp 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-31", "2027-01-02"]
    y-axis "stars" 13 --> 16
    line [14, 15, 15]
```

2026-12-04 14 → 2027-01-02 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `3885c97ccb5d` · [字段定义](../../DATASET.md)*
