# a4webdev/tiacommander-mcp

⭐ 85 · NOASSERTION · 推送 2026-12-11 · [GitHub](https://github.com/a4webdev/tiacommander-mcp) · [官网](https://tiacommander.com/) · 组织维护

**把 MCP 兼容 AI 助手接入西门子 TIA Portal 的 MCP 服务器**

TiaCommander 是一个运行在 Windows 上的 MCP 服务器（stdio 协议，.NET Framework 4.8），通过西门子 TIA Portal 的 Openness API 让 AI 助手以自然语言执行 PLC 编程、项目管理、库操作、硬件配置、交叉引用分析与下载部署。提供 19 个工具、239 个动作，覆盖项目全生命周期；需本机安装 TIA Portal V17–V20 并启用 Openness 组件，无 TIA Portal 时以降级模式启动。以便携 zip 分发，另提供 Claude Desktop 的 .mcpb 安装包；许可为专有的免费 beta。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 19 个 MCP 工具、239 个动作，覆盖 TIA Portal 项目全生命周期
- 通过 Openness API 支持块读写（SCL/LAD/FBD/STL）、下载上传、交叉引用与实时数据
- v3.46 新增 PLC 块 know-how 保护，密码由 Windows 加密存储
- 报警文本与标签表的 XLSX 导入/导出

## 适用场景

- 在 Claude Desktop/Cursor 等 AI 客户端中用自然语言编写和修改 PLC 块
- 通过 AI 助手做项目归档、硬件组态与编译下载到 PLC
- 批量导入导出报警文本与监视表用于文档化

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L6: |**Protocol**|MCP 2024-11-05 (stdio)|
> L17: TiaCommander is an MCP server that connects AI assistants to Siemens TIA Portal via the Openness API. It enables AI
> L58: > **Prerequisite:** Siemens TIA Portal V17 or later must be installed on your machine with the **Openness** compone

## 星数曲线

```mermaid
xychart-beta
    title "a4webdev/tiacommander-mcp 星数(近 14 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-12-03", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 62 --> 86
    line [64, 67, 68, 69, 70, 71, 73, 74, 75, 78, 80, 82, 84, 84]
```

2026-11-20 64 → 2026-12-19 84（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `df9a89d95cad` · [字段定义](../../DATASET.md)*
