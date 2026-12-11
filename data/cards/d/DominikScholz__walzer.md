# DominikScholz/walzer

⭐ 652 · TypeScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/DominikScholz/walzer) · [官网](https://dominikscholz.github.io/walzer/) · 个人维护

**用几行 JavaScript 写歌并在应用内渲染播放的音频库**

Walzer 由两部分组成：浏览器交互编辑器（实时试听每次编辑）和渲染库（歌曲以短文本文件表示，由约 350 KB gzipped 的 WASM 引擎或原生 Rust crate/C 库在运行时用采样乐器、滤波器、混响与 sidechain 混音渲染）。歌曲编译为不含 JavaScript 的 JSON score，同一 Rust 引擎保证浏览器与原生渲染一致。其设计假定大量曲目将由 agent 编写：错误报行号、可命令行渲染 WAV 供 agent 校验，并要求 AI agent 引用所使用版本的最新文档。处于早期阶段，语言符号可能变更；需 Node.js 22.12+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 歌曲为几行 JavaScript，编译为可移植的 JSON score，由约 350 KB gzipped 的 Rust/WASM 引擎运行时渲染
- 提供浏览器 WASM、Rust crate、C 库和 CLI 四种运行途径，渲染结果一致
- 面向 agent 的设计：报错含行号、npm run render 输出 WAV 供校验
- 编辑器在无网络沙箱中编译歌曲

## 适用场景

- 在网页或原生应用/游戏中内嵌程序化背景音乐
- 用实时编辑器边写边听地创作短曲
- 让 AI agent 编写并渲染歌曲后校验 WAV 输出

## 场景标签

 · 领域:音频/音乐编程

## 证据(README 行号)

> L18: Walzer aims to be the three.js of audio. It has two parts:
> L21: - **A rendering library** that plays the finished song inside your app: in the browser as WASM, or natively as a Ru
> L25: Walzer is **AI-first**. Its design assumes an agent will write many of the tracks:

## 星数曲线

```mermaid
xychart-beta
    title "DominikScholz/walzer 星数(近 3 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 0 --> 712
    line [48, 652, 652]
```

2026-12-09 48 → 2026-12-11 652（+604）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `8e0cb3c40280` · [字段定义](../../DATASET.md)*
