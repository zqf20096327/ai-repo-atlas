# TwelveTake-Studios/reaper-mcp

⭐ 177 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/TwelveTake-Studios/reaper-mcp) · [官网](https://twelvetake.com) · 组织维护

**让 AI 助手控制 REAPER 完成混音、母带与 MIDI 制作**

一个 MCP 服务器加 REAPER 内运行的 Lua 桥接脚本，把支持 MCP 的 AI 应用接入用户当前打开的 REAPER 工程。AI 助手可测量轨道响度与音色后执行混音调整、编写和修整 MIDI 声部、设置录音轨道、剪辑音频片段、按流媒体标准测量并渲染母带文件，还能按 Verse/Chorus 等段落标记分区处理。每次修改在 REAPER 撤销历史中独立成步，支持文件夹白名单、工具禁用与工具分组限制，本身不发送录音内容、不建立网络连接。通过 uvx 运行，桥接可经 ReaPack 或手动安装。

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

- AI 助手在打开的 REAPER 工程中测量电平/音色/响度并执行修改
- 每步修改独立记录于 REAPER 撤销历史，可逐步回退
- REAPER_MCP_ALLOWED_PATHS 文件夹白名单与工具分组限制
- 不发送录音，仅传轨道信息与测量数据，无网络连接

## 适用场景

- 用自然语言让 AI 调整混音电平和效果器
- 让 AI 按和弦写贝斯线、鼓型等 MIDI 声部
- 检查母带响度是否达到 Spotify 等平台标准并渲染导出
- 批量设置录音轨道、按歌曲速度变化加节拍器

## 场景标签

 · 领域:音乐制作/桌面工具

## 证据(README 行号)

> L16: Free and open source. Windows, macOS and Linux. Works with Claude Desktop, Claude Code, the ChatGPT
> L126: You need REAPER and an AI app that supports MCP servers. If your AI app can run commands on your
> L150: REAPER MCP has two parts: the server, which your AI app runs, and the bridge, a script that runs

## 星数曲线

```mermaid
xychart-beta
    title "TwelveTake-Studios/reaper-mcp 星数(近 24 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 120 --> 182
    line [125, 126, 127, 129, 131, 133, 137, 138, 139, 143, 144, 145, 148, 152, 153, 154, 159, 164, 166, 168, 170, 175, 177, 177]
```

2026-12-04 125 → 2027-01-02 177（+52）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `bf203b0d4bb4` · [字段定义](../../DATASET.md)*
