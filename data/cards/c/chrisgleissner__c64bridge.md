# chrisgleissner/c64bridge

⭐ 54 · JavaScript · GPL-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/chrisgleissner/c64bridge) · 个人维护

**让编码代理连接并操控 C64 模拟器与 Ultimate 硬件的 MCP 服务器**

以 MCP 服务器形式将 Claude Code、Codex 等 MCP 客户端接入 VICE 模拟器或 Ultimate 系列 C64 设备。代理可启动与调试程序（断点、读屏幕/RAM）、向真实硬件上传程序与挂载磁盘、用 SIDWave 文本格式合成与转换 SID 音乐，并查询内置的 C64 编程知识库。通过 npm 分发，客户端以 stdio 启动；需 Node.js 24+，目标可为 c64u/u2/vice，由 C64_MODE 或配置文件选定。SID 文件重建为实验性功能。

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

- MCP 服务器：运行、断点调试、读取屏幕与 RAM 的闭环测试工具
- 支持 C64 Ultimate、Ultimate 64、U2 系列卡带与 VICE 三类后端
- SIDWave 音乐格式：从 MIDI/ProTracker 转换并生成汇编可用的乐谱与音效
- 内置 C64 编程与硬件知识库供代理查询

## 适用场景

- 让编码代理在模拟器中运行并调试我写的 6510 汇编或 BASIC 程序
- 为 C64 游戏合成 SID 音乐与音效并检查转换损失
- 通过代理向真实 Ultimate 硬件上传 PRG、挂载磁盘并验证运行结果

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L11: C64 Bridge is a Model Context Protocol (MCP) server that connects coding agents such as Claude Code and Codex to th
> L32: Install C64 Bridge by registering it with your client. The client launches `npx -y c64bridge@latest`, which fetches
> L17: - **Run and debug.** Start a program, read the screen or RAM, set breakpoints in VICE, and use the results to fix t

## 星数曲线

```mermaid
xychart-beta
    title "chrisgleissner/c64bridge 星数(近 8 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-05", "2026-12-06", "2026-12-12", "2026-12-23"]
    y-axis "stars" 46 --> 55
    line [47, 48, 50, 51, 52, 53, 54, 54]
```

2026-11-24 47 → 2026-12-23 54（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `1ae64d5d4040` · [字段定义](../../DATASET.md)*
