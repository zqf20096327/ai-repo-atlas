# chrisgleissner/c64bridge

⭐ 55 · JavaScript · GPL-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/chrisgleissner/c64bridge) · 个人维护

**让编码 agent 通过 MCP 控制和编程 C64 模拟器与硬件的服务器**

C64 Bridge 是一个 Model Context Protocol 服务器，把 Claude Code、Codex 等 MCP 客户端连接到 VICE 模拟器或 Ultimate 系列 C64 硬件。agent 可运行和调试程序（断点、读屏幕/RAM）、向真实硬件上传程序和挂载磁盘、用 SIDWave 文本格式创作和转换 SID 音乐，并查询内置的 C64 编程与硬件知识库。需 Node.js 24+ 与 MCP 客户端，目标设备为 VICE 或可达的 Ultimate 硬件；通过 C64_MODE 等环境变量或 JSON 配置文件指定后端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 为 MCP 客户端提供 C64 运行、调试、硬件操作与 SID 音乐工具
- 支持 VICE 模拟器、C64 Ultimate/Ultimate 64 与 U2 系列卡带三类后端，可运行时切换
- 内置 C64 编程与硬件知识库供 agent 查询
- 提供 Claude Code/Codex/Copilot CLI 一行安装命令与主流编辑器配置

## 适用场景

- 让编码 agent 在 VICE 中运行并调试我写的 6510 汇编或 BASIC 程序
- 给 C64 Ultimate 上传程序、挂载磁盘并测试 REU 加载
- 让 agent 把我的 MIDI 曲子转成 C64 SID 音乐并接入游戏

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L11: C64 Bridge is a Model Context Protocol (MCP) server that connects coding agents such as Claude Code and Codex to th
> L15: Your agent can:
> L30: You need Node.js 24 or later with npm, an MCP client, and either VICE or a reachable Ultimate device. Node.js downl

## 星数曲线

```mermaid
xychart-beta
    title "chrisgleissner/c64bridge 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-06", "2026-12-12", "2027-01-01"]
    y-axis "stars" 50 --> 56
    line [51, 52, 53, 54, 55]
```

2026-12-03 51 → 2027-01-01 55（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `6f797635ebf7` · [字段定义](../../DATASET.md)*
