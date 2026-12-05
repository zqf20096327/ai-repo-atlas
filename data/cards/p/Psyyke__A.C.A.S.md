# Psyyke/A.C.A.S

⭐ 201 · JavaScript · GPL-3.0 · 推送 2026-12-03 · [GitHub](https://github.com/Psyyke/A.C.A.S) · [官网](https://acaschess.com) · 个人维护

**棋类网站浏览器助手脚本：用引擎分析给出走法建议**

以用户脚本（userscript）形式安装的开源国际象棋助手，面向 chess.com、lichess.org、pychess.org 等棋站用户。内置多个 WebAssembly 引擎（Fairy Stockfish、Stockfish、Lc0、Maia 等人形风格引擎），可修改 UCI 选项、显示多建议箭头、局面视觉指标与对手预测；支持变体棋（chess960 等）、屏幕读盘、TTS 语音建议、30+ 语言。引擎在独立标签页运行，经 CommLink 跨窗口通信渲染到棋盘。README 警告使用可能违反平台规则，定位为学习工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置多个 WebAssembly 引擎，含 Fairy Stockfish 变体支持与 Maia 人形风格引擎
- 读取屏幕上任意棋盘（screenshare），外部棋盘渲染或 ghost mode 隐藏
- 多引擎并行、各引擎独立设置，可修改 UCI 选项（ELO/depth/multiPV/skill）
- 引擎运行于独立标签页，通过 CommLink 跨窗口通信，30+ 语言翻译

## 适用场景

- 在对局网站实时查看引擎走法建议作为学习参考
- 分析 chess960 与 Fairy Stockfish 变体棋局面
- 用 Maia 等人形风格引擎获得贴近人类棋手的建议
- 通过 TTS 语音接收走法提示

## 场景标签

 · 领域:棋类游戏/辅助工具

## 证据(README 行号)

> L8: A.C.A.S (Advanced Chess Assistance System) is an open-source chess assistant (**not a chess cheat**), designed to he
> L18: * Many built in WebAssembly engines (faster than JS)
> L40: |Stockfish WASM|Chess engine (main engine)|GPL-3.0|

## 星数曲线

```mermaid
xychart-beta
    title "Psyyke/A.C.A.S 星数(近 16 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 179 --> 203
    line [183, 181, 185, 186, 187, 188, 189, 190, 191, 192, 193, 195, 196, 197, 201, 201]
```

2026-11-02 183 → 2026-12-05 201（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `09915c43f73c` · [字段定义](../../DATASET.md)*
