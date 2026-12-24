# Zuehlke/labview-mcp

⭐ 248 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Zuehlke/labview-mcp) · 组织维护

**让 AI 客户端通过 MCP 读取、编写并运行本机 LabVIEW 代码**

一个把运行中的 LabVIEW（2019+）通过 MCP 暴露给 AI 客户端的服务器：读 VI 为文本、从文本生成/编辑 VI、运行 VI 并回读输出、执行构建规范、检索面板与示例、生成项目文档。文件级读写不依赖 LabVIEW（内置 pylabview），仅运行类操作驱动 ActiveX 接口。Windows x64 专用，自述处于 research-grade，写操作会覆盖布局/图标且依赖未公开文件格式，作者建议在副本上工作并用版本控制兜底。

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

- 通过 MCP 使 AI 可读/写/编辑/运行 LabVIEW VI
- 文件级读写不依赖 LabVIEW 运行，内置 pylabview 处理 .vi 容器
- 写操作标记 destructiveHint 需逐次确认，读操作可 allow-list
- 无 MCP 时提供 CLI 直接调用同一批工具

## 适用场景

- 让 Claude Code 等 AI 客户端为本机 LabVIEW 项目生成 VI
- 让 AI 解释现有 VI 的框图逻辑
- 让 AI 为库或项目自动生成 Word 文档

## 场景标签

`代码生成` `文档解析` · 领域:编码与开发

## 证据(README 行号)

> L56: LabVIEW MCP borrows the IDE's own hands. It drives a running LabVIEW, any version from 2019 on, and exposes it over
> L57: MCP, so a VI becomes something an assistant can read as text and
> L138: **You need:** Windows x64, an MCP-capable AI client, and **LabVIEW 2019 or newer**. No

## 星数曲线

```mermaid
xychart-beta
    title "Zuehlke/labview-mcp 星数(近 25 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 155 --> 256
    line [163, 168, 170, 172, 174, 177, 180, 182, 183, 184, 186, 192, 202, 206, 207, 209, 213, 218, 221, 227, 231, 236, 240, 244, 248]
```

2026-11-25 163 → 2026-12-24 248（+85）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `4367d5f2d4cc` · [字段定义](../../DATASET.md)*
