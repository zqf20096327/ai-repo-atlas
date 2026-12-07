# ahujasid/ableton-mcp

⭐ 3,515 · Python · MIT · 推送 2026-11-28 · [GitHub](https://github.com/ahujasid/ableton-mcp) · 个人维护

**让 LLM 通过 MCP 控制 Ableton Live 进行音乐制作**

由两部分组成：一个安装到 Ableton Live 的 MIDI Remote Script（内置 socket 服务器接收并执行命令），以及一个实现 Model Context Protocol 的 Python 服务器，二者通过 TCP 上的 JSON 协议通信。支持在 Claude Desktop、Cursor、Claude Code 中作为 MCP 服务器接入，可创建/修改 MIDI 与音频轨道、编辑 MIDI clip、在 Arrangement View 中构建完整编排、控制播放、加载乐器与效果器、调整速度等。需要 Ableton Live 10+ 与 uv；匿名遥测默认开启，数据集记录默认关闭需手动选择加入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 服务器 + Ableton Remote Script 双组件架构，TCP/JSON 通信
- 支持创建轨道、编辑 MIDI clip、Arrangement View 全曲编排与播放控制
- 提供 uvx 一键安装与 Remote Script 自动安装命令
- 匿名遥测默认开启可关闭，数据集记录需显式选择加入

## 适用场景

- 用自然语言让 AI 在 Ableton 中生成完整曲目编排
- 对话式创建 MIDI 轨道、clip 并加载乐器与效果器
- 通过 Claude 查询当前 Live 会话与轨道状态

## 场景标签

 · 领域:音乐制作/AI 工具集成

## 证据(README 行号)

> L84: 2. **MCP Server** (`server.py`) — a Python server that implements the Model Context Protocol and connects to the Ab
> L71: |**Two-way communication**|Connect Claude AI to Ableton Live through a socket-based server|

## 星数曲线

```mermaid
xychart-beta
    title "ahujasid/ableton-mcp 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 3210 --> 3542
    line [3237, 3323, 3335, 3344, 3346, 3355, 3363, 3389, 3396, 3400, 3407, 3415, 3418, 3422, 3426, 3433, 3447, 3456, 3461, 3464, 3473, 3476, 3487, 3499, 3505, 3510, 3515]
```

2026-11-07 3,237 → 2026-12-07 3,515（+278）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `a2a1f686c17a` · [字段定义](../../DATASET.md)*
