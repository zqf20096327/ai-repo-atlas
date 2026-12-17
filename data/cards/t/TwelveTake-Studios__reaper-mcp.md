# TwelveTake-Studios/reaper-mcp

⭐ 143 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/TwelveTake-Studios/reaper-mcp) · [官网](https://twelvetake.com) · 组织维护

**让 AI 助手通过 MCP 控制音频工作站 REAPER 进行混音与母带制作**

一个 Model Context Protocol 服务器，由 server（AI 应用运行）与 bridge（REAPER 内运行的 Lua 脚本）两部分组成，配合 TwelveTake MCP Analyzer 插件进行电平与响度测量。AI 助手可对已打开的 REAPER 工程执行混音调整、MIDI 编写、录音会话设置、剪辑与母带渲染；每次更改独立记入撤销历史，可限制可访问文件夹与禁用工具，不发送录音音频本身。通过 uvx 运行，支持 ReaPack 安装 bridge。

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

- MCP 服务器 + REAPER 内 bridge 脚本的双组件架构
- 按歌曲段落标记进行分段混音与母带处理
- 响度测量与广播参考录音校准（1.14.2 版通过 435 项检查）
- 文件夹白名单、工具禁用与逐项撤销等访问控制机制

## 适用场景

- 用自然语言让 AI 调整轨道电平、效果与自动化
- 让 AI 按和弦编写贝斯线与鼓点等 MIDI 声部
- 检查母带是否达到流媒体平台响度标准并渲染导出
- 让 AI 自动布置录音轨道、输入与节拍器

## 场景标签

 · 领域:音频/音乐制作工具

## 证据(README 行号)

> L16: Free and open source. Windows, macOS and Linux. Works with Claude Desktop, Claude Code, the ChatGPT
> L126: You need REAPER and an AI app that supports MCP servers. If your AI app can run commands on your
> L150: REAPER MCP has two parts: the server, which your AI app runs, and the bridge, a script that runs

## 星数曲线

```mermaid
xychart-beta
    title "TwelveTake-Studios/reaper-mcp 星数(近 16 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-22", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 113 --> 141
    line [115, 116, 117, 119, 120, 123, 125, 126, 127, 129, 131, 133, 137, 138, 139, 139]
```

2026-11-18 115 → 2026-12-17 139（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `d43dbf6d3eb4` · [字段定义](../../DATASET.md)*
