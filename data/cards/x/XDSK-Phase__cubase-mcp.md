# XDSK-Phase/cubase-mcp

⭐ 3 · Python · 推送 2026-12-31 · [GitHub](https://github.com/XDSK-Phase/cubase-mcp) · 个人维护 · 中文 README

**用 MCP 客户端控制 Windows 版 Cubase Pro 的服务器**

运行在 Windows 上的 Model Context Protocol 服务器，通过原生桥接让 Claude Desktop、Codex、Cursor 等本地 MCP 客户端操作 Cubase Pro 15/16。默认配置提供 81 个工具、8 个资源与 6 个提示，覆盖工程管理、MIDI 编辑、混音、自动化、VST 插件与 Kontakt 8 音色管理、经校验的 WAV 导出。原生桥接使用逆向工程得到的未公开接口，需从源码构建，且需与特定 Cubase 版本号匹配；另有离线 MIDI/音色文件工具不依赖 Cubase 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 81 个工具覆盖工程、MIDI、混音、自动化、VST/Kontakt 8 与导出
- 原生桥接运行于 Cubase 进程内，支持批处理编辑与撤销历史管理
- 离线模式可检查/拆分/合并 MIDI 文件、编辑 Serum 2/Vital/Phase Plant 音色
- core/full/maintenance 三种工具配置（49/81/84 个工具）

## 适用场景

- 通过对话让 AI 客户端批量整理音轨、编写 MIDI 与自动化曲线
- 离线处理标准 MIDI 文件与合成器音色预设
- 在 DAW 中批量导出分轨 WAV 并校验文件

## 场景标签

 · 领域:音乐制作/AI 工具链

## 证据(README 行号)

> L16: Control **Cubase Pro 15** from Claude, Codex, Cursor or another local MCP client. The default profile includes **81
> L96: > The native bridge runs inside Cubase and uses undocumented interfaces identified through reverse engineering. It 
> L111: You need a licensed copy of Cubase Pro, Visual Studio with **Desktop development with C++** (MSVC x64) and the Win

## 星数曲线

```mermaid
xychart-beta
    title "XDSK-Phase/cubase-mcp 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2027-01-01 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `135e33e37c42` · [字段定义](../../DATASET.md)*
