# Razee4315/NetLogo-MCP

⭐ 30 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/Razee4315/NetLogo-MCP) · [官网](https://razee4315.github.io/NetLogo-MCP/) · 个人维护

**让 AI 助手通过对话创建、运行并分析 NetLogo 模型的 MCP 服务器**

面向 NetLogo 的 MCP 服务器（作者称首个），使 Claude 等 AI 助手以自然语言对话方式创建、运行和分析基于主体的模型。提供 25 个工具：创建带滑块/开关等界面控件的模型、逐 tick 收集数据、运行 BehaviorSpace 并行参数扫描、导出视图 PNG、检查世界状态与网格，并集成 CoMSES Net 模型库检索。支持 GUI 与 headless 两种模式，需 Python 3.10+、JDK 11+ 与手动下载的 NetLogo 7.0+，另提供内置 NetLogo 镜像的 Docker 镜像（仅 headless）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 25 个 MCP 工具：模型创建、仿真运行、数据收集、PNG 导出与状态检查
- BehaviorSpace 并行参数扫描（headless 启动器）
- CoMSES Net 集成：检索并运行经同行评审的 ABM 模型
- 支持 11 种 MCP 客户端配置，附 Zero-Config 自动安装提示

## 适用场景

- 通过对话让 AI 代写并运行 NetLogo 仿真
- 在课程作业中批量做参数扫描实验
- 检索并安全运行 CoMSES Net 上的公开 ABM 模型

## 场景标签

 · 领域:科研工具/基于主体建模

## 证据(README 行号)

> L11: The first MCP (Model Context Protocol) server for NetLogo — enabling AI assistants to create, run, and analyze agen
> L13: **Works with:** Claude Code, Claude Desktop, Cursor, Windsurf, VS Code (Copilot), Cline, Continue, Roo Code, Zed, O
> L42: See docs/TOOLS.md for the full reference of all 25 tools, widget schema, and prompts.

## 星数曲线

```mermaid
xychart-beta
    title "Razee4315/NetLogo-MCP 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-23", "2026-12-26"]
    y-axis "stars" 27 --> 31
    line [28, 29, 30, 30]
```

2026-11-27 28 → 2026-12-26 30（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `7bf6dd5daa7a` · [字段定义](../../DATASET.md)*
