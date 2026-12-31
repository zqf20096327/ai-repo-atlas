# Zuehlke/labview-mcp

⭐ 271 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Zuehlke/labview-mcp) · 组织维护

**让 AI 客户端读取、编写并运行本机 LabVIEW 代码的 MCP 服务器**

以 MCP 服务器形式运行于 Windows 本机，将运行中的 LabVIEW（2019 及更新版本）暴露给支持 MCP 的 AI 客户端：VI 可作为文本被读取与生成，支持读取框图、生成并保存 .vi、就地编辑、作为顶层 VI 运行并读回输出、执行构建规范、检索已安装选板与示例，以及把库/项目导出为带结构图的 Word 文档。文件级读写由内置的 pylabview 处理，无需运行 LabVIEW；仅运行类操作调用 LabVIEW。写操作带 destructiveHint 并每次要求确认。另提供 CLI 直接调用同一套工具，并附 8 个 LabVIEW 专用 agent。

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

- VI 读写无需运行 LabVIEW，由内置 pylabview 解析 .vi 容器
- 运行/单元测试/项目工具类操作驱动本机 LabVIEW 完成
- 读操作带 readOnlyHint 可允许列表，写操作每次提示确认
- 支持 MCP 服务器之外的同功能 CLI（LabVIEWMCP.exe）

## 适用场景

- 让 AI 助手为数据文件生成并验证一个 LabVIEW VI
- 让助手解释现有 VI 的框图功能并补充错误处理
- 把 LabVIEW 库或项目自动生成带结构图的 Word 文档
- 在 MCP 被策略禁止时通过 shell 让 agent 调用同一工具集

## 场景标签

`代码生成` `文档解析` · 领域:编码与开发

## 证据(README 行号)

> L15: **An AI assistant that can read, write and run the LabVIEW code on your machine.**
> L56: LabVIEW MCP borrows the IDE's own hands. It drives a running LabVIEW, any version from 2019 on, and exposes it over
> L57: MCP, so a VI becomes something an assistant can read as text and

## 星数曲线

```mermaid
xychart-beta
    title "Zuehlke/labview-mcp 星数(近 26 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 168 --> 280
    line [177, 180, 182, 183, 184, 186, 192, 202, 206, 207, 209, 213, 218, 221, 227, 231, 236, 240, 244, 248, 255, 258, 262, 263, 268, 271]
```

2026-12-02 177 → 2026-12-31 271（+94）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `36ab84e93d20` · [字段定义](../../DATASET.md)*
