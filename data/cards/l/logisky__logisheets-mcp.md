# logisky/logisheets-mcp

⭐ 41 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/logisky/logisheets-mcp) · 个人维护

**给 AI agent 提供可确定性计算的表格引擎的 MCP 服务器**

基于 Rust 编写的表格引擎 LogiSheets 的 MCP 服务器，通过 stdio 运行在本机，不开放网络端口。核心机制是 Block：命名的表格，按行键和字段名寻址，字段公式整列声明一次，引用使用 BLOCKREF 而非单元格坐标，避免模型手工调整行号导致的错位。最终输出真实 .xlsx 文件，含图表引用与块 schema，供后续会话通过 list_blocks/describe_block 直接读取。默认提供 32 个工具，包括 goal_seek 与 preview_changes（场景在临时分支上运行）。安装需 Node 24+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Block 结构按名称寻址，公式整列声明，引用不依赖单元格坐标
- 输出真实 .xlsx，图表存储引用而非值，源数据修改后自动重算
- schema 与块描述写入文件，新会话可一次调用恢复结构信息
- goal_seek 反向求解与 preview_changes 多场景一次调用（临时分支运行）

## 适用场景

- 让 agent 构建财务模型并保存为可继续编辑的 .xlsx
- 跨会话交接表格模型，新会话直接读取 schema 而非逐格推断
- 批量假设分析（如敏感性矩阵）而不逐个往返调用

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L10: An MCP server over
> L12: in Rust. MIT, runs on your machine, opens no sockets.
> L169: Requires Node 24+.

## 星数曲线

```mermaid
xychart-beta
    title "logisky/logisheets-mcp 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 40 --> 42
    line [41, 41]
```

2026-12-04 41 → 2027-01-02 41（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `78bafbd95194` · [字段定义](../../DATASET.md)*
