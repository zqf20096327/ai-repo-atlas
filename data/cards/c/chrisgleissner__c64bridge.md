# chrisgleissner/c64bridge

⭐ 54 · JavaScript · GPL-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/chrisgleissner/c64bridge) · 个人维护

**让编码代理通过 MCP 控制 C64 模拟器与 Ultimate 硬件**

C64 Bridge 是一个 Model Context Protocol 服务器，将 Claude Code、Codex 等 MCP 客户端连接到 VICE 模拟器或 Ultimate 系列 C64 设备。代理可运行调试程序（读屏、读内存、设断点）、上传程序/挂载磁盘/修改硬件设置、通过 SIDWave 格式作曲转换播放 SID 音乐，并查询内置的 C64 编程与硬件知识库。通过 npm 分发，客户端以 stdio 方式启动本地服务器，支持 C64U/U2/VICE 三类后端及运行时切换。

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

- 运行与调试：启动程序、读取屏幕/RAM、在 VICE 中设置断点
- 驱动真实硬件：上传程序、挂载磁盘、修改 C64 Ultimate/Ultimate 64/U2 设置
- SIDWave 文本格式与编译器：从 MIDI/ProTracker 转换 SID 音乐并接入游戏构建
- 内置 C64 编程与硬件知识库供代理查询

## 适用场景

- 让编码代理在模拟器或真机上编写并自测 C64 BASIC/汇编程序
- 为 C64 游戏开发配乐并构建进游戏
- 通过代理管理 Ultimate 硬件上的程序、磁盘与设置

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L11: C64 Bridge is a Model Context Protocol (MCP) server that connects coding agents such as Claude Code and Codex to th
> L32: Install C64 Bridge by registering it with your client. The client launches `npx -y c64bridge@latest`, which fetches

## 星数曲线

```mermaid
xychart-beta
    title "chrisgleissner/c64bridge 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-05", "2026-12-06", "2026-12-12", "2026-12-26"]
    y-axis "stars" 49 --> 55
    line [50, 51, 52, 53, 54, 54]
```

2026-11-27 50 → 2026-12-26 54（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `4e1982799436` · [字段定义](../../DATASET.md)*
