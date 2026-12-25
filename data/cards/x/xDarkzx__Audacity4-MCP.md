# xDarkzx/Audacity4-MCP

⭐ 11 · Python · Apache-2.0 · 推送 2026-10-14 · [GitHub](https://github.com/xDarkzx/Audacity4-MCP) · [官网](https://pypi.org/project/audacity4-mcp/) · 个人维护

**让 AI 助手通过 MCP 驱动 Audacity 4 完成音频编辑**

为缺少脚本接口的 Audacity 4 提供 MCP 服务器：通过编译进配套 Audacity 分叉的本地 TCP 桥接，暴露 159 个工具，覆盖效果、剪辑、标签、VST3 参数控制、本地 Whisper 转录与一键母带/清理流水线。音频处理全部本地运行，不依赖云端 API。需自行用 MSVC/Qt/CMake 编译配套分叉；Python 服务器通过 pip 安装，支持按工具画像裁剪上下文。状态为早期 alpha，仅 Windows/MSVC 工具链经端到端验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 159 个工具、12 类，含实时 VST3 参数级控制
- 9 条一键分析式清理/母带流水线（播客、有声书、人声等）
- 本地 Whisper 转录并写回标签/SRT/VTT
- 工具画像机制可裁剪每回合发送的 schema token 量

## 适用场景

- 清理播客录音并输出到广播响度
- 用自然语言操作 VST3 EQ 参数链
- 按静音切分访谈并逐段导出
- 本地转录并按句生成标签

## 场景标签

 · 领域:音频工具/AI 集成

## 证据(README 行号)

> L25: Audacity4MCP puts one back. It connects any MCP-compatible AI assistant to Audacity 4 — editing, effects, VST3 plug
> L107: Audacity 4 has no scripting surface, so the bridge is compiled into a fork of it: **Audacity4-Dev-MCP**. Build it 
> L168: **159 tools across 12 categories.** Full reference: **docs/TOOLS.md**.

## 星数曲线

```mermaid
xychart-beta
    title "xDarkzx/Audacity4-MCP 星数(近 5 点)"
    x-axis ["2026-10-18", "2026-10-19", "2026-12-21", "2026-12-24", "2026-12-25"]
    y-axis "stars" 2 --> 12
    line [3, 4, 10, 11, 11]
```

2026-10-18 3 → 2026-12-25 11（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `2251d323b4b8` · [字段定义](../../DATASET.md)*
