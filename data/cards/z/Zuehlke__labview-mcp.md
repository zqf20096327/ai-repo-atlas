# Zuehlke/labview-mcp

⭐ 258 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/Zuehlke/labview-mcp) · 组织维护

**让 AI 助手读写并运行本机 LabVIEW 代码的 MCP 服务器**

通过 MCP 协议把运行中的 LabVIEW（2019 及更新版本）暴露给 AI 客户端：以文本形式读取 VI/项目/库的框图结构，从文本生成、校验并保存 .vi 文件，就地编辑现有框图，运行顶层 VI 并回读输出，执行构建规范，搜索已安装的调色板与示例，并附带可把工程导出为 Word 文档的 agent。读写文件不依赖运行中的 LabVIEW 或 Python 安装（内置 pylabview），运行/渲染等操作才调用 LabVIEW。写操作带 destructiveHint 每次确认。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 以文本读取/生成/编辑/运行 .vi，覆盖 LabVIEW 2019+
- 内置 pylabview，纯文件读写无需运行中的 LabVIEW 与 Python
- 提供 8 个 LabVIEW agent 与读写分级确认机制（readOnlyHint/destructiveHint）
- 同一可执行文件提供 CLI 直调工具，绕过 MCP 服务器

## 适用场景

- 让 Claude Code 等客户端为我的 LabVIEW 工程生成带校验的 VI
- 让助手解读现有 .vi 的框图并补充错误处理
- 把 LabVIEW 库或项目自动整理成带结构图的文档

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L56: LabVIEW MCP borrows the IDE's own hands. It drives a running LabVIEW, any version from 2019 on, and exposes it over
> L57: MCP, so a VI becomes something an assistant can read as text and
> L138: **You need:** Windows x64, an MCP-capable AI client, and **LabVIEW 2019 or newer**. No

## 星数曲线

```mermaid
xychart-beta
    title "Zuehlke/labview-mcp 星数(近 26 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 159 --> 267
    line [168, 170, 172, 174, 177, 180, 182, 183, 184, 186, 192, 202, 206, 207, 209, 213, 218, 221, 227, 231, 236, 240, 244, 248, 255, 258]
```

2026-11-27 168 → 2026-12-26 258（+90）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `76c5cc1167e5` · [字段定义](../../DATASET.md)*
