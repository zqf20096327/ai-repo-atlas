# yokadeeds-dev/yoka-cubase-mcp

⭐ 11 · Python · AGPL-3.0 · 推送 2026-11-22 · [GitHub](https://github.com/yokadeeds-dev/yoka-cubase-mcp) · 个人维护

**让 AI 经 MCU 协议闭环控制 Cubase 的 MCP 服务器**

面向使用 Claude Code 等 MCP 客户端的音乐制作人：通过 Mackie Control 协议（经 loopMIDI）以闭环方式控制 Cubase，附带 AHK 热键桥、MIDI 音符录制及 Nicker 混音/母带知识层，共 64 个工具。每次操作等待 DAW 回执并返回 verified 状态，工具按绿/黄/红三区标注读写风险，支持 dry_run 预览。Windows 实测可用，macOS 仅有 Stub。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 闭环验证：每条控制指令等待 DAW 回执并返回 verified: true/false
- 64 个 MCP 工具覆盖状态读取、轨道/音量/走带控制与 MIDI 录制
- 附 91 个 Steinberg 原厂插件的 CC 映射，可按名控制 VST 参数
- 工具按绿（只读）/黄（可撤销）/红（破坏性）分区并支持 dry_run

## 适用场景

- 用自然语言让 AI 切换 Cubase 轨道、调整音量与走带
- 让 AI 读取工程状态（模式、走带、8 条 Strip 的 Vol/Mute/Solo/VU）
- 让 AI 自主录制 MIDI 音符序列
- 获取母带链、频率掩蔽冲突等混音建议并应用到工程

## 场景标签

 · 领域:音乐制作/桌面工具

## 证据(README 行号)

> L13: Ein **MCP-Server mit 64 Tools**, ansprechbar von Claude Code (oder jedem MCP-Client) aus. Die zentrale Idee: Statt 
> L32: - **Closed-Loop:** Jede Steuer-Aktion wartet auf das DAW-Echo und meldet `verified: true/false` — kein Hoffen, dass

## 星数曲线

```mermaid
xychart-beta
    title "yokadeeds-dev/yoka-cubase-mcp 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-17", "2026-12-24"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-04 10 → 2026-12-24 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `71d394699961` · [字段定义](../../DATASET.md)*
