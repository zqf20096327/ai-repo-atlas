# Noirmiles/FL-Studio-MCP-Tool

⭐ 3 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/Noirmiles/FL-Studio-MCP-Tool) · 个人维护

**通过 MCP 让 Claude/ChatGPT 等控制 FL Studio 混音与编曲**

一个 FL Studio MCP server，运行在 Windows 上，通过 loopMIDI 与 FL Studio 内置 MIDI 脚本通信。连接 Claude、ChatGPT 等 AI 应用后，AI 可读取混音器、添加并调整插件、在钢琴卷帘写入旋律/和弦/鼓点、编程 step sequencer、测量响度与频率平衡、导出 WAV/MP3 并支持撤销。安装依赖 uv、loopMIDI 与 FL Studio（2026/21.2.3 测试通过）；尚不支持录音与成品分轨拆分，macOS/Linux 不支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 MCP 协议以精确参数控制 FL Studio 混音器、插件与钢琴卷帘
- 带撤销层与回读校验：改动后读取数值确认生效
- 内置混音笔记检索与音频分析（响度、频率平衡、瞬态、立体声宽度）
- 附状态窗口诊断安装各环节问题

## 适用场景

- 用自然语言让 AI 给音轨加 EQ 并调整增益
- 让 AI 编写四和弦进行与鼓点 pattern
- 让 AI 检查混音响度失衡并推荐已有插件
- 通过 AI 导出带分轨的 WAV/MP3

## 场景标签

 · 领域:音乐制作/桌面工具

## 证据(README 行号)

> L7: An FL Studio MCP server and AI assistant for mixing and beat making. Ask Claude,
> L27: MCP is the
> L120: Your AI app picks a tool, such as `find_plugins` or `set_track`. The server on

## 星数曲线

```mermaid
xychart-beta
    title "Noirmiles/FL-Studio-MCP-Tool 星数(近 2 点)"
    x-axis ["2026-12-27", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-27 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `23f2778f6c36` · [字段定义](../../DATASET.md)*
