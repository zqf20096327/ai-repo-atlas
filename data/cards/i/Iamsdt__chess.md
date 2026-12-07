# Iamsdt/chess

⭐ 38 · TypeScript · 推送 2026-12-04 · [GitHub](https://github.com/Iamsdt/chess) · [官网](https://iamsdt.github.io/chess/) · 个人维护

**浏览器内的 AI 国际象棋教练：引擎分析加 LLM 讲解**

纯浏览器运行的国际象棋训练平台：Stockfish 编译为 WASM 在本地做多 PV 分析、局面评估与威胁检测，叠加 Gemini/GPT-4o 生成的走法讲解与对话式教练，按棋手水平调整措辞。训练模块含 44 道战术谜题、54 条开局线路、21 个残局场景与失误复盘；整局分析输出走法质量分级与准确率。需 Node.js 18+ 构建运行，无后端服务器；不配 API key 时棋类分析与训练功能仍可离线使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Stockfish 18 WASM 引擎在浏览器本地运行分析，无需服务器
- Gemini + GPT-4o 对话式教练提供走法理由讲解
- 44 谜题/54 开局/21 残局的训练模块与失误复盘
- 整局分析输出走法质量分级与准确率

## 适用场景

- 在浏览器里分析对局并理解每步棋背后的思路
- 练习开局线路和经典残局技巧
- 复盘自己的对局找出失误并查看改进建议

## 场景标签

 · 领域:游戏/棋类训练

## 证据(README 行号)

> L8: No installation. No servers required. Runs entirely in your browser.
> L26: By combining **Stockfish engine analysis** with **large language models**, the system behaves like a **real chess c
> L193: The project still works **fully offline for chess analysis and training** without API keys.

## 星数曲线

```mermaid
xychart-beta
    title "Iamsdt/chess 星数(近 7 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-16", "2026-11-21", "2026-12-04", "2026-12-07"]
    y-axis "stars" 30 --> 39
    line [31, 34, 35, 36, 37, 38, 38]
```

2026-11-07 31 → 2026-12-07 38（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `d8cbcfcb8ee4` · [字段定义](../../DATASET.md)*
