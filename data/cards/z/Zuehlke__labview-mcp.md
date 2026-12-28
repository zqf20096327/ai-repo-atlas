# Zuehlke/labview-mcp

⭐ 263 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/Zuehlke/labview-mcp) · 组织维护

**让 AI 助手读取、编写并运行本机 LabVIEW 代码的 MCP 服务器**

一个把本机运行的 LabVIEW 暴露为 MCP 工具的服务器，适用于 2019 及以上版本。AI 客户端通过它把 .vi 作为文本读取与生成：读写项目文件、就地编辑框图、运行顶层 VI、执行构建规范、检索已安装的调色板与示例，并附带文档生成等八个 agent。文件读写由内置的 pylabview 处理，无需运行 LabVIEW；运行类操作通过 ActiveX 驱动 LabVIEW。声明为研究级，写入工具会覆盖原文件，LabVIEW 升级可能改变内部文件格式。仅支持 Windows x64。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 将 .vi 以文本形式读取与生成，支持 .lvproj/.lvlib
- 读写文件无需运行 LabVIEW，由内置 pylabview 完成
- 写操作带 destructiveHint 每次确认，读操作带 readOnlyHint 可放行
- 附 CLI 模式，客户端不能跑 MCP 时可直接执行工具

## 适用场景

- 让 AI 助手读懂现有 VI 的框图并解释功能
- 用自然语言生成一个读取并排序文件的 VI
- 给已有 VI 就地添加错误处理
- 把 LabVIEW 库或项目导出为带结构图的 Word 文档

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L56: LabVIEW MCP borrows the IDE's own hands. It drives a running LabVIEW, any version from 2019 on, and exposes it over
> L57: MCP, so a VI becomes something an assistant can read as text and
> L138: **You need:** Windows x64, an MCP-capable AI client, and **LabVIEW 2019 or newer**. No

## 星数曲线

```mermaid
xychart-beta
    title "Zuehlke/labview-mcp 星数(近 26 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 163 --> 272
    line [172, 174, 177, 180, 182, 183, 184, 186, 192, 202, 206, 207, 209, 213, 218, 221, 227, 231, 236, 240, 244, 248, 255, 258, 262, 263]
```

2026-11-29 172 → 2026-12-28 263（+91）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `93956b6131b9` · [字段定义](../../DATASET.md)*
