# PdB333/cortex

⭐ 36 · C++ · MIT · 推送 2026-11-13 · [GitHub](https://github.com/PdB333/cortex) · 个人维护

**Windows 逆向分析工作台，AI agent 可经 MCP 驱动**

面向 Windows 软件的内存扫描、调试与静态分析工作台，集扫描器、内存查看、反汇编、调试、补丁、追踪于一体，可读取 PE、.NET 程序集、Electron .asar 及 50+ 文件格式。同一引擎提供桌面 GUI、命令行与 MCP server 三种使用方式；AI agent 通过 `cortex.exe mcp` 调用工具，默认只读，写操作需操作者显式开启并在 AI Activity 面板中可见。反编译需另行安装 Ghidra、ILSpy、Vineflower 等外部引擎。提供 Windows 安装包与便携 zip。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 扫描、调试、反汇编、补丁、追踪共用同一引擎与项目
- MCP server 让 AI agent 调用工具，每次调用在桌面实时可见
- 默认 Read-only，写操作需 `--allow-writes` 且 agent 无法自行授予权限
- 内置解析 50+ 文件格式（Mach-O、ELF、GGUF、ONNX、SQLite 等），只读不执行

## 适用场景

- 对自己拥有的程序做内存值扫描并定位写入指令
- 静态检查 Electron 应用的 IPC 通道与 .NET 程序集类型
- 让 AI agent 在受控只读模式下执行内存扫描与断点分析

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5: Memory scanner, debugger and reverse-engineering workspace for Windows software in one native app.
> L6: It reads files as well as live processes, can use Ghidra, ILSpy and live debuggers, and has an MCP server so an AI a
> L29: - **Built for agents, watched by people.** `cortex.exe mcp` is a native MCP server. Each tool call an agent makes s

## 星数曲线

```mermaid
xychart-beta
    title "PdB333/cortex 星数(近 5 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-15", "2026-11-27", "2026-12-08"]
    y-axis "stars" 32 --> 37
    line [33, 34, 35, 36, 36]
```

2026-11-08 33 → 2026-12-08 36（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `45c0e8a959fe` · [字段定义](../../DATASET.md)*
