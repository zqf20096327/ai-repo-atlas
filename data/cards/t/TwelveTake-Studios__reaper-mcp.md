# TwelveTake-Studios/reaper-mcp

⭐ 153 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/TwelveTake-Studios/reaper-mcp) · [官网](https://twelvetake.com) · 组织维护

**让 AI 助手通过 MCP 控制 REAPER 做混音、编曲与母带**

以 MCP server 形式运行的工具（uvx 启动），配合 REAPER 内运行的 Lua bridge 与 TwelveTake MCP Analyzer 插件，把 AI 助手接入当前打开的 REAPER 工程：助手可测量轨道电平与响度、调整 FX 与自动化、编写与修整 MIDI、设置录音轨道、剪辑 take、按段落混音并渲染成品文件。每次修改单独记入 REAPER undo 历史；不发送录音音频，仅发送工程信息；自身不联网。支持 Windows/macOS/Linux，通过 ReaPack 或手动复制脚本安装 bridge。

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

- 混音/MIDI/录音/剪辑/母带/渲染工具经 MCP 暴露给 AI 助手
- 按 Verse/Chorus 等段落标记进行分段混音与响度对比
- 每次修改为独立 undo 步骤；支持目录白名单与工具分组限制
- 发布前在 REAPER 7.86 内做 476 项检查，响度读数对照广播参考录音校验

## 适用场景

- 用自然语言让助手调整人声电平、清理低频、铺开和声
- 让助手按和弦写贝斯线、整理鼓的时值并保留律动
- 检查母带响度是否达到流媒体平台要求并导出专辑曲目

## 场景标签

 · 领域:音乐制作/AI 工具集成

## 证据(README 行号)

> L7: REAPER MCP brings your AI assistant into the project you have open in REAPER. Tell it what you want
> L16: Free and open source. Windows, macOS and Linux. Works with Claude Desktop, Claude Code, the ChatGPT
> L126: You need REAPER and an AI app that supports MCP servers. If your AI app can run commands on your

## 星数曲线

```mermaid
xychart-beta
    title "TwelveTake-Studios/reaper-mcp 星数(近 19 点)"
    x-axis ["2026-11-24", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 114 --> 156
    line [117, 119, 120, 123, 125, 126, 127, 129, 131, 133, 137, 138, 139, 143, 144, 145, 148, 152, 153]
```

2026-11-24 117 → 2026-12-23 153（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `675f062c8cd9` · [字段定义](../../DATASET.md)*
