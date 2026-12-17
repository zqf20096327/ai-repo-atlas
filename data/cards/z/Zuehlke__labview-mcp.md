# Zuehlke/labview-mcp

⭐ 221 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/Zuehlke/labview-mcp) · 组织维护

**让 AI 客户端读写并运行本机 LabVIEW 代码的 MCP 服务器**

通过 LabVIEW 内置的 gRPC 服务与打包的 pylabview 库，将运行中的 LabVIEW 以 MCP 协议暴露给 AI 客户端：VI 的框图可被读取为文本，AI 生成的文本经校验后写成真实 .vi 文件，并可就地编辑、作为顶层 VI 运行、执行构建规范与生成 Word 文档。提供双引擎路由：需要 LabVIEW 许可的 AIXML 引擎负责创建，无需 LabVIEW 的 pylabview 引擎负责读取与逐字节编辑。声明为研究级状态，写操作会直接覆盖原文件，要求在副本上工作并先提交版本控制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 通过 MCP 使 VI 可被 AI 以文本形式读取、生成、编辑与运行
- 双引擎路由 pylv_route：AIXML 创建 + pylabview 无许可读写
- 8 个 LabVIEW agent 与 15 个类工具随插件分发
- 只读工具带 readOnlyHint 可允许列表，写操作每次提示确认

## 适用场景

- 让 Claude Code 等客户端为本项目生成并验证新的 VI
- 对现有 LabVIEW 工程就地添加错误处理等修改
- 把库、类或项目自动生成带结构图的 Word 文档
- 搜索已安装面板与 NI 示例以复用现成 VI

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L63: LabVIEW MCP borrows the IDE's own hands. It drives a running LabVIEW, any version from 2020 (older not tested) on, 
> L64: MCP, so a VI becomes something an assistant can read as text and

## 星数曲线

```mermaid
xychart-beta
    title "Zuehlke/labview-mcp 星数(近 24 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 147 --> 224
    line [153, 154, 156, 158, 160, 161, 163, 168, 170, 172, 174, 177, 180, 182, 183, 184, 186, 192, 202, 206, 207, 209, 213, 218]
```

2026-11-18 153 → 2026-12-17 218（+65）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `63af8a1462dc` · [字段定义](../../DATASET.md)*
