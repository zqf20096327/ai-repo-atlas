# cdmx-in/itop-mcp

⭐ 19 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/cdmx-in/itop-mcp) · [官网](https://cdmx.in) · 组织维护

**让 AI 助手用自然语言查询 iTop ITSM 的 MCP 服务器**

一个面向 iTop ITSM 的 Model Context Protocol 服务器（Python，只读）：AI 客户端（Claude Desktop、Claude Code、Open WebUI 等）发起自然语言问题，服务器自动识别 iTop 类、构建查询并返回可读结果。内置 smart_query_v2 与 list_operations 两个工具、12 个专用类处理器与通用处理器，支持 SLA 截止期分析、分组计数与模糊名称匹配。通过 uvx/pip 安装，支持 stdio 与 Streamable HTTP 两种传输；仓库另含一个不同步维护的 TypeScript 移植目录 nodejs/。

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

- smart_query_v2 自然语言查询，自动类检测（12 个专用处理器+通用处理器）
- SLA 与截止期分析：违约、按时、未按时关闭
- 只读设计：仅发送 core/get 与 list_operations 两种 REST 操作
- 支持 stdio 与 Streamable HTTP 传输，随附 systemd 单元示例

## 适用场景

- 用对话方式查询工单、CMDB 资产与人员信息，免写 OQL
- 检查 SLA 违约与按时关闭情况
- 按组织、状态、位置等维度统计服务器/PC/虚拟机

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L17: A Model Context Protocol server for iTop ITSM. Your assistant (Claude Desktop, Claude Code, Open WebUI, …) asks a q
> L29: - 🔒 **Read-only**: the server only ever reads from iTop
> L39: pip install itop-mcp  # or install with pip

## 星数曲线

```mermaid
xychart-beta
    title "cdmx-in/itop-mcp 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-26"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-12-23 19 → 2026-12-26 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `94bd79c613b1` · [字段定义](../../DATASET.md)*
