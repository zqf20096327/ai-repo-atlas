# Zuehlke/labview-mcp

⭐ 271 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Zuehlke/labview-mcp) · 组织维护

**让 AI 助手读写并运行本机 LabVIEW 代码的 MCP 服务器**

通过 MCP 协议将本机运行的 LabVIEW（2019 及更新版本）暴露给 AI 客户端：以文本形式读取 VI 框图、从文本生成并保存 .vi、就地编辑、执行 VI 并回读输出、执行构建规范、检索已安装面板与示例，并附带把库/项目导出为 Word 文档的 agent。VI 文件的读写由内置 pylabview 处理，无需 Python；运行类操作通过 ActiveX 驱动 LabVIEW。写入工具带 destructiveHint 需确认，项目自述为 research-grade，建议在副本上操作并用版本控制兜底。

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

- 以文本形式读取、生成、编辑并运行 .vi 文件（LabVIEW 2019+）
- 内置 pylabview 处理 VI 文件，运行时操作经 ActiveX 驱动 LabVIEW
- 提供 8 个 LabVIEW agent（VI 生成/编辑/文档/类/DQMH/单元测试）
- 写操作强制确认提示，读操作可 allow-list

## 适用场景

- 让 AI 助手解释现有 VI 的功能结构
- 用自然语言生成带校验的新 VI 并保存到工程
- 让 AI 就地给现有 VI 添加错误处理等修改
- 把 LabVIEW 库或项目自动生成带结构图的文档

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
    x-axis ["2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 171 --> 280
    line [180, 182, 183, 184, 186, 192, 202, 206, 207, 209, 213, 218, 221, 227, 231, 236, 240, 244, 248, 255, 258, 262, 263, 268, 271, 271]
```

2026-12-03 180 → 2027-01-01 271（+91）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `a3cb8d096d36` · [字段定义](../../DATASET.md)*
