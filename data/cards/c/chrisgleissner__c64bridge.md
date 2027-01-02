# chrisgleissner/c64bridge

⭐ 55 · JavaScript · GPL-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/chrisgleissner/c64bridge) · 个人维护

**MCP 服务器：让编码 agent 连接并控制 C64 模拟器/硬件**

一个 Model Context Protocol 服务器，把 Claude Code、Codex 等编码 agent 接到 VICE 模拟器或 Ultimate 系列 C64 硬件上。agent 可运行和调试程序（断点、读屏幕/RAM）、向硬件上传程序和挂载磁盘、用内置 SIDSource 工具作曲并转换 MIDI/ProTracker、查询内置的 C64 编程知识库。通过 npx 以 stdio 方式运行，需 Node.js 24+、一个 MCP 客户端以及 VICE（含 C64 ROM）或可达的 Ultimate 设备；用 C64_MODE 等环境变量选择目标。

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

- 通过 MCP 让编码 agent 运行、调试 C64 程序并读取屏幕/RAM
- 支持 C64 Ultimate、Ultimate 64、U2 系列卡带与 VICE 四类目标
- 内置 SIDSource 音乐工具链：作曲、MIDI/ProTracker 转换、渲染与音效构建
- 内置 C64 编程与硬件知识库供 agent 查询

## 适用场景

- 让 agent 编写并在模拟器/真机上运行调试 C64 汇编或 BASIC 程序
- 用自然语言驱动 agent 为 C64 游戏作曲并生成音效代码
- 通过 agent 上传程序、挂载磁盘、配置 Ultimate 硬件功能（REU/UCI/UPIC）

## 场景标签

`编码 Agent` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L11: C64 Bridge is a Model Context Protocol (MCP) server that connects coding agents such as Claude Code and Codex to th
> L32: Install C64 Bridge by registering it with your client. The client launches `npx -y c64bridge@latest`, which fetches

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `431b78207bf7` · [字段定义](../../DATASET.md)*
