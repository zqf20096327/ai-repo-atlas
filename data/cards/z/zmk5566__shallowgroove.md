# zmk5566/shallowgroove

⭐ 14 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/zmk5566/shallowgroove) · [官网](https://zmk5566.github.io/shallowgroove/) · 个人维护 · 中文 README

**音乐人使用的插件化 LLM 辅助 DAW，支持 MCP 控制**

面向 macOS 与 Windows 的数字音频工作站，采用 everything-is-a-plugin 设计（灵感来自 DeepSeek Harness 论文），DAW 本身也是一个插件。提供 MIDI 录制与钢琴卷帘编辑、Session/Arrangement 双视图、基于 Faust 语言的乐器与效果器（DSP 源码可实时编辑）、波形/频谱/语谱图查看。可通过 MCP 由 Codex 或 DeepSeek Harness 控制编曲，或使用无头 CLI 编辑音频/MIDI 并导出 WAV；可选 DeepSeek 助手使用用户自己的 API key 辅助写音符、编排 clip 和编写 patch。另有 HexBlocks 六边形硬件模块用于参数控制与自动化录制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 MCP 接受 Codex 或 DeepSeek Harness 控制，支持无头 CLI 导出 WAV
- 乐器与效果基于 Faust DSP 语言，可实时编辑源码并听到混音变化
- MIDI 录制、Session/Arrangement 视图、clip 复用与变体派生
- HexBlocks 硬件模块映射与自动化录制

## 适用场景

- 录制 MIDI、编辑钢琴卷帘并完成整首编曲
- 用 Faust 编写自定义乐器与效果并即时试听
- 通过 MCP 让外部 agent 操控编曲流程
- 用无头 CLI 批量编辑音频/MIDI 并导出 WAV

## 场景标签

 · 领域:音频/音乐制作工具

## 证据(README 行号)

> L3:  Everything is a Plugin... including a Digital Audio Workstation.
> L26: The optional DeepSeek assistant can edit notes, arrange clips and help write patches using your own API key.

## 星数曲线

```mermaid
xychart-beta
    title "zmk5566/shallowgroove 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-31", "2027-01-02"]
    y-axis "stars" 12 --> 15
    line [13, 14, 14]
```

2026-12-18 13 → 2027-01-02 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `da17658d6f8b` · [字段定义](../../DATASET.md)*
