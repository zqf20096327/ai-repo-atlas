# chrisgleissner/c64bridge

⭐ 54 · JavaScript · GPL-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/chrisgleissner/c64bridge) · 个人维护

**MCP 服务器：让编码 agent 运行与调试 C64 程序**

以 MCP 服务器形式连接 Claude Code、Codex 等 coding agent 与 VICE 模拟器或 C64 Ultimate/Ultimate 64/U2 硬件。提供运行调试（断点、屏幕/RAM 读取）、程序上传与磁盘挂载、SID 音乐合成（内置 SIDWave 文本格式与编译器，支持 MIDI/ProTracker 转换），以及 C64 编程与硬件知识库检索。经 npm 分发，由 MCP 客户端以 stdio 启动本地服务器；需要 Node.js 24 及以上，且需可达的 VICE 或 Ultimate 设备。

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

- 在 VICE 中运行程序、设断点、读取屏幕与 RAM 供 agent 修复代码
- 向 C64 Ultimate/Ultimate 64/U2 硬件上传程序、挂载磁盘、改设置
- SIDWave 文本格式：编写、转换（MIDI/ProTracker）与渲染 SID 音乐
- 内置 C64 编程与硬件知识库检索

## 适用场景

- 让 AI agent 编写并调试 6510 汇编或 BASIC 程序
- 在真实 Ultimate 硬件上验证游戏的光栅时序与 REU 加载
- 将 MIDI 曲目转换为 C64 SID 音乐并了解转换损失

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L11: C64 Bridge is a Model Context Protocol (MCP) server that connects coding agents such as Claude Code and Codex to th
> L17: - **Run and debug.** Start a program, read the screen or RAM, set breakpoints in VICE, and use the results to fix t
> L32: Install C64 Bridge by registering it with your client. The client launches `npx -y c64bridge@latest`, which fetches

## 星数曲线

```mermaid
xychart-beta
    title "chrisgleissner/c64bridge 星数(近 5 点)"
    x-axis ["2026-11-29", "2026-12-05", "2026-12-06", "2026-12-12", "2026-12-28"]
    y-axis "stars" 50 --> 55
    line [51, 52, 53, 54, 54]
```

2026-11-29 51 → 2026-12-28 54（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `c134d96040ce` · [字段定义](../../DATASET.md)*
