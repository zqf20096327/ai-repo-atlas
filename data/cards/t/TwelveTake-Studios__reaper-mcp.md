# TwelveTake-Studios/reaper-mcp

⭐ 175 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/TwelveTake-Studios/reaper-mcp) · [官网](https://twelvetake.com) · 组织维护

**让 AI 助手通过 MCP 控制 REAPER 进行混音、MIDI 与母带制作**

一个 MCP 服务器，将 AI 助手接入 REAPER（DAW），使其能对打开的项目执行混音调整、MIDI 编写、录音设置、剪辑、响度测量与母带渲染。工作方式为：AI 应用运行 server，REAPER 内通过 Lua bridge 脚本（配 TwelveTake MCP Analyzer 插件）通信；不发送音频本身，只发送轨道设置、MIDI 音符与测量数据。支持 Claude Desktop/Claude Code、ChatGPT 桌面版、Cursor 等 MCP 客户端。通过 uvx 运行，bridge 可由 ReaPack 或手动安装。提供文件夹访问限制与工具禁用等权限控制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 助手直接操作 REAPER 项目：调音量/FX、写 MIDI、剪辑、渲染母带
- 只发送项目元数据与测量数据，不发送录音本身，服务器不联网
- 每次修改独立进入 REAPER 撤销历史，可逐步回退
- 支持按文件夹限制访问范围、按名称禁用工具与工具分组

## 适用场景

- 用自然语言让助手调整混音，如人声音量、低频冲突清理
- 让助手按和弦写贝斯线或鼓点，并做量化与移调
- 按流媒体响度标准检查并导出母带文件

## 场景标签

 · 领域:音乐制作/AI 工具

## 证据(README 行号)

> L7: REAPER MCP brings your AI assistant into the project you have open in REAPER. Tell it what you want
> L17: desktop app, Codex, Gemini CLI, GitHub Copilot, Cursor and other AI apps that support MCP servers.

## 星数曲线

```mermaid
xychart-beta
    title "TwelveTake-Studios/reaper-mcp 星数(近 24 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 115 --> 180
    line [120, 123, 125, 126, 127, 129, 131, 133, 137, 138, 139, 143, 144, 145, 148, 152, 153, 154, 159, 164, 166, 168, 170, 175]
```

2026-12-02 120 → 2026-12-31 175（+55）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `d26bbce7bf43` · [字段定义](../../DATASET.md)*
