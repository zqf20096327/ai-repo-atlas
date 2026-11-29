# a4webdev/tiacommander-mcp

⭐ 70 · NOASSERTION · 推送 2026-11-20 · [GitHub](https://github.com/a4webdev/tiacommander-mcp) · [官网](https://tiacommander.com/) · 组织维护

**通过 MCP 将 AI 助手接入西门子 TIA Portal 的服务器**

以 .NET Framework 4.8 运行的 MCP 服务器，通过 Siemens Openness API 将 MCP 兼容的 AI 客户端连接到 TIA Portal（V17–V20），提供 19 个工具、239 个动作，覆盖 PLC 编程、项目管理、库操作、硬件组态、交叉引用分析与下载部署，全部经自然语言驱动。分发形式为免安装的便携 zip 与 Claude Desktop 的 .mcpb 包；运行前提是本机装有启用 Openness 组件的 TIA Portal，缺失时以降级模式启动。许可为专有（免费 beta）。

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

- 19 个工具、239 个动作覆盖 TIA Portal 项目生命周期
- 支持块（SCL/LAD/FBD/STL）、UDT、标签表、报警文本、监控表的读写与 XLSX/CSV 导入导出
- 编译校验的 PLC 下载/上传与在线状态、实时值读取
- 提供 Claude Desktop .mcpb 扩展包与免安装便携包

## 适用场景

- 用自然语言让 AI 助手创建和编辑 PLC 块与数据类型
- 对 TIA 项目做交叉引用分析与未使用块清理
- 向 PLC 编译下载并读取运行中的实时数据与诊断

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L17: TiaCommander is an MCP server that connects AI assistants to Siemens TIA Portal via the Openness API. It enables AI
> L21: **19 tools, 239 actions** covering the full TIA Portal project lifecycle.
> L58: > **Prerequisite:** Siemens TIA Portal V17 or later must be installed on your machine with the **Openness** compone

## 星数曲线

```mermaid
xychart-beta
    title "a4webdev/tiacommander-mcp 星数(近 16 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-29"]
    y-axis "stars" 48 --> 72
    line [50, 51, 52, 53, 50, 58, 60, 61, 62, 63, 64, 67, 68, 69, 70, 70]
```

2026-10-27 50 → 2026-11-29 70（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `64d51c76cb25` · [字段定义](../../DATASET.md)*
