# chrisgleissner/c64bridge

⭐ 51 · JavaScript · GPL-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/chrisgleissner/c64bridge) · 个人维护

**让编程 agent 通过 MCP 控制和测试 C64 模拟器与硬件**

一个 Model Context Protocol 服务器，把 Claude Code、Codex 等 MCP 客户端连接到 VICE 模拟器或 Ultimate 系列 C64 硬件。提供运行与调试（断点、读屏/RAM、单步）、程序上传、磁盘挂载与设备设置、SID 音乐创作与转换（SIDWave）以及内置 C64 编程知识库检索等工具。运行需 Node.js 24+，经 npx 注册后由客户端以 stdio 启动，支持 c64u/u2/vice 三种后端并可在运行时切换。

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

- 在 VICE 中运行与调试程序：断点、单步、读屏与读 RAM
- 对 C64 Ultimate/Ultimate 64/U2 硬件上传程序、挂载磁盘、修改设置
- SIDWave：SID 音乐作曲、MIDI/ProTracker 转换及面向 64tass/ACME/ca65 的编译
- 内置 C64 编程与硬件知识库检索工具

## 适用场景

- 让编程 agent 写完 C64 程序后在模拟器里运行并核对屏幕输出
- 用 agent 为 C64 游戏创作并编译 SID 音乐与音效
- 通过自然语言操作 C64 Ultimate 硬件的配置、文件与外设

## 场景标签

 · 领域:开发者工具/复古计算

## 证据(README 行号)

> L11: C64 Bridge is a Model Context Protocol (MCP) server that connects coding agents such as Claude Code and Codex to th
> L32: Install C64 Bridge by registering it with your client. The client launches `npx -y c64bridge@latest`, which fetches

## 星数曲线

```mermaid
xychart-beta
    title "chrisgleissner/c64bridge 星数(近 9 点)"
    x-axis ["2026-10-30", "2026-11-06", "2026-11-08", "2026-11-13", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-02"]
    y-axis "stars" 38 --> 52
    line [41, 39, 41, 43, 47, 48, 50, 51, 51]
```

2026-10-30 41 → 2026-12-02 51（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `51995b9c58de` · [字段定义](../../DATASET.md)*
