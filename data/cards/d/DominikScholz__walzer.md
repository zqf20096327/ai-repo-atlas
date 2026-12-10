# DominikScholz/walzer

⭐ 652 · TypeScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/DominikScholz/walzer) · [官网](https://dominikscholz.github.io/walzer/) · 个人维护

**让开发者/agent 用几行 JavaScript 为应用写歌的音频渲染库**

由浏览器编辑器与小型渲染引擎（约 350 KB gzip WASM，或 Rust crate/C 库）两部分组成：歌曲以 Strudel 兼容的 pattern 语言写成 JavaScript，编译为无 JavaScript 的 JSON score，由 Rust 引擎在运行时用采样乐器、滤波、混响与 sidechain 混音渲染。面向要在应用或游戏中内置程序化音乐的开发者，也明确为 AI agent 写歌设计：报错带行号、可命令行渲染 WAV 供 agent 校验。运行需 Node.js 22.12+，改引擎或原生使用需 Rust。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 歌曲为几行 JavaScript，编译为可移植 JSON score 由 Rust/WASM 引擎运行时渲染
- Strudel 兼容 pattern 语言，MIT 许可（Strudel 为 AGPL）
- npm run render 命令行输出 WAV，浏览器与原生引擎渲染同一音频
- 命名轨道、intensity 分层淡入与 .during() 小节窗口等面向应用内嵌音乐的功能

## 适用场景

- 给应用或游戏内置循环背景音乐，按 intensity 让音乐跟随场景
- 让 AI agent 编写歌曲并通过命令行渲染 WAV 自检
- 在浏览器实时编辑器中边写边听地创作 pattern 音乐

## 场景标签

 · 领域:音频/开发工具

## 证据(README 行号)

> L15: Walzer aims to be the three.js of audio. It has two parts:
> L18: - **A rendering library** that plays the finished song inside your app: in the browser as WASM, or natively as a Ru
> L22: Walzer is **AI-first**. Its design assumes an agent will write many of the tracks:

## 星数曲线

```mermaid
xychart-beta
    title "DominikScholz/walzer 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-10"]
    y-axis "stars" 0 --> 712
    line [48, 652]
```

2026-12-09 48 → 2026-12-10 652（+604）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `9ee0eb888a67` · [字段定义](../../DATASET.md)*
