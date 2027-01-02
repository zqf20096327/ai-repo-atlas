# chrisgleissner/c64bridge

⭐ 55 · JavaScript · GPL-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/chrisgleissner/c64bridge) · 个人维护

**让编码 Agent 通过 MCP 控制和编程 C64 模拟器与硬件的桥接服务器**

一个 Model Context Protocol 服务器，把 Claude Code、Codex 等 MCP 客户端连接到 VICE 模拟器或 C64 Ultimate/Ultimate 64/U2 硬件。Agent 可运行调试程序（断点、读屏、读 RAM）、上传程序与挂载磁盘、生成精灵与图形、用 SIDSource 作曲转换播放 SID 音乐，并查询内置的 C64 编程知识库。通过 npm 包分发，客户端以 stdio 启动本地服务器；需 Node.js 24+、一个 MCP 客户端以及 VICE 或可达的 Ultimate 设备。README 自述 35 组测试中 32 组任务完成更快，并附测试方法说明。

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

- 通过 MCP 让编码 Agent 运行、调试 C64 程序（VICE 断点、RAM/屏幕读取）
- 控制真实硬件：上传程序、挂载磁盘、修改 Ultimate 设备设置
- 内置 SIDSource 音乐工具链：作曲、MIDI/ProTracker 转换、渲染与播放
- 内置 C64 编程与硬件知识库供 Agent 查询

## 适用场景

- 让 AI 编码代理在模拟器或真机上编写并调试 6502/6510 汇编与 BASIC 程序
- 用 Agent 为 C64 游戏生成图形、精灵与 SID 音乐音效
- 把 MIDI 或 ProTracker 曲目转换为 C64 SID 格式并检查转换损失

## 场景标签

`编码 Agent` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L11: C64 Bridge is a Model Context Protocol (MCP) server that connects coding agents such as Claude Code and Codex to th
> L35: Install C64 Bridge by registering it with your client. The client launches `npx -y c64bridge@latest`, which fetches

## 星数曲线

```mermaid
xychart-beta
    title "chrisgleissner/c64bridge 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-12", "2027-01-01", "2027-01-02"]
    y-axis "stars" 50 --> 56
    line [51, 52, 53, 54, 55, 55]
```

2026-12-04 51 → 2027-01-02 55（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `cf11037fe248` · [字段定义](../../DATASET.md)*
