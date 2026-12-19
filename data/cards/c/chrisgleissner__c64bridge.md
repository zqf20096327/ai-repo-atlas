# chrisgleissner/c64bridge

⭐ 54 · JavaScript · GPL-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/chrisgleissner/c64bridge) · 个人维护

**让编码 Agent 经 MCP 控制 C64 硬件与 VICE 模拟器**

以 Model Context Protocol 服务器形式运行（npm 包、stdio 启动），把 Claude Code、Codex、GitHub Copilot CLI 等编码客户端连接到 VICE 模拟器或 Ultimate 系列 C64 硬件。提供运行与调试（断点、读屏、读 RAM）、向真实硬件上传程序与挂载磁盘、SID 音乐创作转换与播放，以及内置 C64 编程与硬件知识库检索。运行需 Node.js 24+ 与 MCP 客户端，目标设备需可达或安装 C64 ROM；SID 文件重建为实验性。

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

- MCP 服务器经 stdio 接入 Claude Code/Codex/Copilot 等客户端
- 支持 VICE 断点调试、读屏/RAM 的运行-检查循环
- 可在 C64 Ultimate/Ultimate 64/U2 硬件上上传程序与挂载磁盘
- 内置 SIDWave 文本格式编译器用于 SID 音乐创作与转换

## 适用场景

- 让编码 Agent 在 VICE 上写并调试 6510 汇编/BASIC 程序
- 用 AI Agent 开发 C64 游戏并验证画面与输入反应
- 将 MIDI/ProTracker 曲目转换为 C64 SID 音乐
- 通过对话操控 Ultimate 硬件的加载、存储与配置

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L11: C64 Bridge is a Model Context Protocol (MCP) server that connects coding agents such as Claude Code and Codex to th
> L17: - **Run and debug.** Start a program, read the screen or RAM, set breakpoints in VICE, and use the results to fix t
> L32: Install C64 Bridge by registering it with your client. The client launches `npx -y c64bridge@latest`, which fetches

## 星数曲线

```mermaid
xychart-beta
    title "chrisgleissner/c64bridge 星数(近 9 点)"
    x-axis ["2026-11-20", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-05", "2026-12-06", "2026-12-12", "2026-12-19"]
    y-axis "stars" 42 --> 55
    line [43, 47, 48, 50, 51, 52, 53, 54, 54]
```

2026-11-20 43 → 2026-12-19 54（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `c5edfeafa50d` · [字段定义](../../DATASET.md)*
