# Zuehlke/labview-mcp

⭐ 240 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/Zuehlke/labview-mcp) · 组织维护

**让 AI 助手读写运行本机 LabVIEW 代码的 MCP 服务器**

通过 MCP 协议驱动本机运行的 LabVIEW（2019+），使 AI 客户端能以文本形式读取 VI 结构图、从文本生成并保存 .vi、就地编辑、顶层执行并回读输出、执行构建规范、检索面板与示例，并附带将库/类/项目生成 Word 文档的 agent。文件读写由内嵌 pylabview 完成，运行类操作需 LabVIEW。仅支持 Windows x64，README 自述处于 research-grade，写入工具会覆盖原文件，需配合版本控制使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取 VI 为文本、从文本生成并验证 .vi、就地编辑与执行
- 内嵌 pylabview 使文件级读写无需运行 LabVIEW
- 提供 8 个 LabVIEW agent 与按只读/破坏性提示分级的工具权限
- 不支持 MCP 的客户端可用同一可执行文件的 CLI 直接调用工具

## 适用场景

- 让 AI 助手解释现有 VI 的框图逻辑
- 用自然语言生成并保存一个可运行的 VI
- 为现有 VI 添加错误处理或运行单元测试
- 将 LabVIEW 库或项目自动生成文档

## 场景标签

`AI 助手` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L15: **An AI assistant that can read, write and run the LabVIEW code on your machine.**
> L56: LabVIEW MCP borrows the IDE's own hands. It drives a running LabVIEW, any version from 2019 on, and exposes it over
> L57: MCP, so a VI becomes something an assistant can read as text and

## 星数曲线

```mermaid
xychart-beta
    title "Zuehlke/labview-mcp 星数(近 24 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 154 --> 247
    line [161, 163, 168, 170, 172, 174, 177, 180, 182, 183, 184, 186, 192, 202, 206, 207, 209, 213, 218, 221, 227, 231, 236, 240]
```

2026-11-23 161 → 2026-12-22 240（+79）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `fcfdbcd33f3e` · [字段定义](../../DATASET.md)*
