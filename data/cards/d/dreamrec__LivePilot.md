# dreamrec/LivePilot

⭐ 106 · Python · NOASSERTION · 推送 2026-12-03 · [GitHub](https://github.com/dreamrec/LivePilot) · [官网](https://github.com/dreamrec/LivePilot) · 个人维护

**把 MCP 兼容 AI 客户端接入 Ableton Live 12 进行音乐编辑的 MCP 服务器**

LivePilot 通过 Remote Script 与 MCP 服务器将 AI 客户端连接到 Ableton Live 12，提供 474 个工具（57 个域），覆盖音符、编曲、乐器、效果器、机架与路由的读取与编辑；支持前后音频对比（listen_ab）、5264 条浏览器条目的设备图谱快照与 120 个富化档案。依赖 Node.js 18+、Python 3.12+ 与 Live 12；可选 Analyzer 需 Max for Live。Remote Script 同一时刻仅接受一个 TCP 客户端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 474 个工具覆盖 57 个域，控制 Live 的音符/乐器/效果/编排/路由
- capture_audio 与 listen_ab 支持改动前后音频测量对比
- 内置 5264 条浏览器条目快照与 120 个设备富化档案
- 按 Live 版本划分 Core/Enhanced/Full/Collaborative 四个能力层级

## 适用场景

- 用自然语言让 AI 客户端编辑 Live 中的编曲与音色
- 改动音色前用 A/B 音频对比辅助决策
- 在机架内定位子设备参数并做调制映射
- 发现并加载 Live 浏览器中的设备与预设

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L17: LivePilot connects an MCP-compatible AI client to Ableton Live 12. Edit notes,
> L112: - **MCP server:** validates requests, routes commands, runs offline analysis,
> L49: LivePilot works with Codex, Claude Code, Cursor, VS Code, Windsurf, and other MCP

## 星数曲线

```mermaid
xychart-beta
    title "dreamrec/LivePilot 星数(近 15 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-04", "2026-12-05"]
    y-axis "stars" 88 --> 107
    line [91, 89, 94, 96, 97, 96, 98, 99, 100, 101, 103, 104, 105, 106, 106]
```

2026-11-02 91 → 2026-12-05 106（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `02ecea1d37af` · [字段定义](../../DATASET.md)*
