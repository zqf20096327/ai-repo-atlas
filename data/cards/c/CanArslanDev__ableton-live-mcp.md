# CanArslanDev/ableton-live-mcp

⭐ 21 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/CanArslanDev/ableton-live-mcp) · 个人维护

**让 AI 助手通过 MCP 完整控制 Ableton Live 的服务器**

由 ahujasid/ableton-mcp 分叉而来的 MCP 服务器加 Live Remote Script，暴露完整的 Live Object Model，并新增约 40 个工具、工作流 prompt 与 Live 12.3 适配。功能覆盖轨道/设备/片段/自动化的读写、乐理生成器（和弦、鼓点、贝斯、土耳其 makam/usul）、音频分析与混音诊断，以及基于 Demucs、Basic Pitch、CLAP、MusicGen 的 stem 分离、audio-to-MIDI、样本搜索与文本生成音频。AI 任务由 uv 在独立环境中运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 暴露完整 Live Object Model（lom_get/set/call）与批量命令执行
- 乐理生成器与土耳其 makam/usul 支持含 .ascl 调音导出
- 集成 Demucs/Basic Pitch/CLAP/MusicGen 做音频分析与生成
- agent_changes 撤销、快照 A/B、MCP elicitation 删除确认等安全机制

## 适用场景

- 用自然语言让 AI 助手搭建和编排 Live 工程
- 对现有混音做电平、掩蔽、相位与响度诊断
- 从参考曲目拆解结构并按 blueprint 重建

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: **Give an AI assistant the whole of Ableton Live, not just a handful of commands.**
> L5: An MCP server and Live Remote Script that expose the complete Live Object Model,
> L67: |**Machine learning**|`separate_stems` splits a mix into drums, bass, vocals and other with Demucs, optionally onto

## 星数曲线

```mermaid
xychart-beta
    title "CanArslanDev/ableton-live-mcp 星数(近 7 点)"
    x-axis ["2026-11-26", "2026-11-29", "2026-12-14", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-25"]
    y-axis "stars" 13 --> 22
    line [14, 15, 16, 17, 18, 21, 21]
```

2026-11-26 14 → 2026-12-25 21（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `7a2fccd5db0b` · [字段定义](../../DATASET.md)*
