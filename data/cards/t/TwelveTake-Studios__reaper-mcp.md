# TwelveTake-Studios/reaper-mcp

⭐ 164 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/TwelveTake-Studios/reaper-mcp) · [官网](https://twelvetake.com) · 组织维护

**MCP 服务器：让 AI 助手控制 REAPER 完成混音、母带与 MIDI 制作**

连接 AI 助手与 REAPER 数字音频工作站的 MCP 服务器：助手可读取工程信息并调整电平与效果、编写和修改 MIDI 声部、设置录音轨、剪辑片段、按流媒体响度标准测量混音并渲染成品文件。全部改动以独立命名步骤写入 REAPER 撤销历史，可逐条回退；不发送录音本身，仅传输工程元数据，且服务器不发起任何网络连接。含文件夹白名单、工具禁用与工具分组等访问限制机制，经 ReaPack 或手工脚本安装桥接组件。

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

- 覆盖混音、MIDI 声部、录音设置、剪辑、母带测量与渲染的控制工具集
- 每次改动作为 REAPER 撤销历史的独立步骤，支持 Ctrl+Z 逐条回退
- 不传输录音，仅发送轨道名、设置、MIDI 音符与测量数据；服务器零网络连接
- 文件夹白名单、REAPER_MCP_DISABLED_TOOLS 与工具分组限制访问范围

## 适用场景

- 用自然语言让 AI 调整混音电平和效果
- 让 AI 按 Spotify 响度标准检查并修正母带
- 让 AI 编写跟随和弦的贝斯线或鼓型
- 按 Verse/Chorus 段落标记分节自动化混音

## 场景标签

 · 领域:音乐制作/AI 工具链

## 证据(README 行号)

> L7: REAPER MCP brings your AI assistant into the project you have open in REAPER. Tell it what you want
> L16: Free and open source. Windows, macOS and Linux. Works with Claude Desktop, Claude Code, the ChatGPT
> L150: REAPER MCP has two parts: the server, which your AI app runs, and the bridge, a script that runs

## 星数曲线

```mermaid
xychart-beta
    title "TwelveTake-Studios/reaper-mcp 星数(近 22 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 113 --> 168
    line [117, 119, 120, 123, 125, 126, 127, 129, 131, 133, 137, 138, 139, 143, 144, 145, 148, 152, 153, 154, 159, 164]
```

2026-11-27 117 → 2026-12-26 164（+47）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `15fae29ffabb` · [字段定义](../../DATASET.md)*
