# CanArslanDev/ableton-live-mcp

⭐ 21 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/CanArslanDev/ableton-live-mcp) · 个人维护

**让 AI 助手通过 MCP 全面控制 Ableton Live 的服务器**

由 MCP 服务器与 Ableton Live Remote Script 组成，将 Live Object Model 完整暴露给 AI 助手，覆盖曲目概览、混音与轨道管理、剪辑与音符编辑、编排与自动化、快照 A/B、浏览器检索与鼓组构建等约百余个工具；另含乐理生成器（和弦进行、鼓型、贝斯线、土耳其 makam/usul）、和声分析与音频测量（响度、混音诊断）。Fork 自 ahujasid/ableton-mcp 并新增约 40 个工具。要求 Live 11/12、Python 3.10+，部分 ML 功能（Demucs、Basic Pitch、CLAP、MusicGen）按需下载模型权重，MusicGen 权重限非商业使用。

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

- 通用桥接 Live Object Model 的 lom_get_object/lom_set_property/lom_call_method 与批量执行 run_batch
- 乐理生成器与 24 种土耳其 makam/usul 支持，可写 .ascl 调谐文件
- 音频分析工具链：measure_levels、mix_doctor 遮蔽诊断、compare_to_reference、实时分析仪
- ML 任务：Demucs 分轨、Basic Pitch 音频转 MIDI、CLAP 语义找采样、MusicGen 文本生成音频

## 适用场景

- 用自然语言让 AI 助手在 Ableton Live 里写和弦、鼓型与旋律
- 对混音做电平、遮蔽与响度诊断并给出调整建议
- 把参考曲目拆解后在工程里重建
- 通过 MCP 客户端远程查看与控制 Live 工程

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: **Give an AI assistant the whole of Ableton Live, not just a handful of commands.**
> L5: An MCP server and Live Remote Script that expose the complete Live Object Model,
> L70: |**Panels**|In clients that support MCP Apps (Claude Desktop, claude.ai), 22 tools show an interactive panel with t

## 星数曲线

```mermaid
xychart-beta
    title "CanArslanDev/ableton-live-mcp 星数(近 8 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-29", "2026-12-14", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 12 --> 22
    line [13, 14, 15, 16, 17, 18, 21, 21]
```

2026-11-22 13 → 2026-12-21 21（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `d795e5db69e7` · [字段定义](../../DATASET.md)*
