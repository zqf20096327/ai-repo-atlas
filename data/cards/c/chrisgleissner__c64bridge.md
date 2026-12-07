# chrisgleissner/c64bridge

⭐ 53 · JavaScript · GPL-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/chrisgleissner/c64bridge) · 个人维护

**连接编码 agent 与 C64 模拟器/硬件的 MCP 服务器**

一个 Model Context Protocol 服务器，把 Claude Code、Codex、GitHub Copilot 等编码 agent 连接到 VICE 模拟器或 C64 Ultimate/Ultimate 64/U2 硬件。提供运行与调试（断点、读屏读 RAM）、向硬件上传程序、挂载磁盘、改设置、SID 音乐合成（SIDWave 格式与编译器，支持 MIDI/ProTracker 转换）以及内置 C64 编程与硬件知识库检索。通过 npx 以 stdio 本地服务器运行，需 Node.js 24+，目标设备与后端经环境变量或 JSON 配置指定，可运行时切换后端。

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

- 支持 VICE 断点调试、读屏/读 RAM、符号文件标签断点
- 驱动真实硬件：上传 PRG、挂载磁盘、捕获视频/立体声音频
- SIDWave 文本格式编译 SID 音乐，列出转换损失，支持 64tass/ACME/ca65
- 内置 C64 编程与硬件知识库检索，运行时 c64_select_backend 切换后端

## 适用场景

- 让编码 agent 在 VICE 中运行并自检 C64 BASIC/汇编程序
- 开发 C64 游戏时让 agent 调试代码、规划内存布局与帧预算
- 把 MIDI 或 ProTracker 曲目转换为 C64 SID 音乐
- 在 C64 Ultimate 真机上测试 REU 加载、UCI 网络等特性

## 场景标签

 · 领域:开发者工具/复古计算

## 证据(README 行号)

> L11: C64 Bridge is a Model Context Protocol (MCP) server that connects coding agents such as Claude Code and Codex to th
> L32: Install C64 Bridge by registering it with your client. The client launches `npx -y c64bridge@latest`, which fetches
> L17: - **Run and debug.** Start a program, read the screen or RAM, set breakpoints in VICE, and use the results to fix t

## 星数曲线

```mermaid
xychart-beta
    title "chrisgleissner/c64bridge 星数(近 10 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-13", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 38 --> 54
    line [39, 41, 43, 47, 48, 50, 51, 52, 53, 53]
```

2026-11-07 39 → 2026-12-07 53（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `c0e3d4f66e89` · [字段定义](../../DATASET.md)*
