# Iamsdt/chess

⭐ 42 · TypeScript · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/Iamsdt/chess) · [官网](https://iamsdt.github.io/chess/) · 个人维护

**面向国际象棋学习者的浏览器内 AI 教练与引擎分析平台**

Chess King 是一个完全运行在浏览器中的国际象棋训练平台：集成编译为 WASM 的 Stockfish 引擎做本地局面分析（Multi-PV、评估条、最佳着法、威胁检测），并接入 Gemini 与 GPT-4o 提供对话式 AI 教练，用自然语言解释每个着法的战术思路与战略计划。训练模块包括 44 个战术谜题、54 条开局线路、21 个残局场景与失误复盘；支持完整对局分析、着法质量分类、PGN/FEN、IndexedDB 存储，以及一个自定义 Minimax 引擎对弈。需 Node.js 18+ 构建；无 API key 时棋类分析与训练功能仍可离线使用，仅 AI 教练功能需要密钥。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Stockfish 18 (WASM) 完全在浏览器内运行引擎分析，无需服务器
- Gemini + GPT-4o 驱动的对话式 AI 教练，按水平自适应讲解
- 战术谜题、开局训练、残局训练与失误复盘模块
- 完整对局分析与着法质量分类（accuracy、blunder 检测）

## 适用场景

- 我想理解每个最佳着法背后的战术与战略思路
- 课后做战术谜题、开局线路和残局训练
- 复盘自己的对局，找出失误并得到改进建议

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L20: **Chess King** is an AI-powered chess training platform designed to help players understand chess deeply rather tha
> L26: By combining **Stockfish engine analysis** with **large language models**, the system behaves like a **real chess c
> L28: The application runs **entirely in the browser**, using WebAssembly for engine analysis and modern AI models for na

## 星数曲线

```mermaid
xychart-beta
    title "Iamsdt/chess 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-18", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 36 --> 44
    line [37, 38, 39, 38, 39, 41, 43, 42]
```

2026-12-03 37 → 2027-01-01 42（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `7e5bcd994558` · [字段定义](../../DATASET.md)*
