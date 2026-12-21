# TwelveTake-Studios/reaper-mcp

⭐ 148 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/TwelveTake-Studios/reaper-mcp) · [官网](https://twelvetake.com) · 组织维护

**MCP server：让 AI 助手直接操作 REAPER 做混音、MIDI 与母带**

连接 AI 助手与 REAPER 数字音频工作站的 Model Context Protocol server，由 server（AI 应用运行）与 bridge（REAPER 内运行的 Lua 脚本）及 JSFX 分析插件组成。功能覆盖混音（电平/效果调整）、MIDI 编写与整理、录音会话设置、剪辑、按流媒体标准的响度测量与母带渲染、按歌曲段落标记的分区处理。不发送录音文件，只传输项目元数据与测量数据，且不发起网络连接。Windows/macOS/Linux 可用，通过 uvx 运行，bridge 支持 ReaPack 或手动安装。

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

- MCP 协议接入 Claude Desktop、ChatGPT 桌面版、Cursor 等 MCP 客户端
- 响度测量按广播级参考录音校验，与已发布限值匹配
- 每次修改作为独立命名步骤写入 REAPER 撤销历史，可逐步回退
- 文件夹白名单、工具禁用等访问限制机制

## 适用场景

- 用自然语言让 AI 调整混音电平和效果
- 让 AI 按和弦写 bass 线、整理 MIDI 音符
- 按 Spotify 等流媒体响度标准检查并修正母带
- 限制 AI 助手只能访问指定的项目文件夹

## 场景标签

 · 领域:音乐制作/AI 工具集成

## 证据(README 行号)

> L7: REAPER MCP brings your AI assistant into the project you have open in REAPER. Tell it what you want
> L126: You need REAPER and an AI app that supports MCP servers. If your AI app can run commands on your
> L150: REAPER MCP has two parts: the server, which your AI app runs, and the bridge, a script that runs

## 星数曲线

```mermaid
xychart-beta
    title "TwelveTake-Studios/reaper-mcp 星数(近 17 点)"
    x-axis ["2026-11-22", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 114 --> 151
    line [117, 119, 120, 123, 125, 126, 127, 129, 131, 133, 137, 138, 139, 143, 144, 145, 148]
```

2026-11-22 117 → 2026-12-21 148（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `d9140442d320` · [字段定义](../../DATASET.md)*
