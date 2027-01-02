# DominikScholz/walzer

⭐ 1,060 · TypeScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/DominikScholz/walzer) · [官网](https://dominikscholz.github.io/walzer/) · 个人维护

**让开发者与 AI 用几行 JS 写歌并在应用中播放的音乐引擎**

Walzer 提供两部分：浏览器交互式编辑器（人或 agent 写歌并实时试听）与小型渲染引擎（浏览器 WASM、Rust crate、C 库或 CLI），歌曲编译为不含 JavaScript 的 JSON score 后由同一 Rust 代码渲染相同音频。设计假定 agent 写多数曲目：报错带行号、score 可被 agent 读取检查、CLI 可渲染 WAV 且缺样本时按名称报错。语言记法源自 Tidal Cycles，标注为实验性、版本间可能变动；运行需 Node.js 22.12+。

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

- 歌曲为短文本文件，由约 350 KB gzipped WASM 引擎运行时渲染采样乐器与效果
- AI-first 设计：报错带行号、score 可检查、`npm run render` 支持 agent 无浏览器渲染
- 浏览器 WASM 与原生 Rust/C 引擎渲染相同音频，CLI 输出 WAV 即应用播放内容
- 编辑器在无网络沙箱中编译每首歌

## 适用场景

- 为应用或游戏嵌入跟随强度的程序化背景音乐
- 用几行 JavaScript 进行 live coding 写作歌曲
- 让 AI agent 生成曲目并用 CLI 渲染 WAV 自检

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L21: - **A rendering library** that plays the finished song inside your app: in the browser as WASM, or natively as a Ru
> L25: Walzer is **AI-first**. Its design assumes an agent will write many of the tracks:

## 星数曲线

```mermaid
xychart-beta
    title "DominikScholz/walzer 星数(近 23 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 1161
    line [48, 652, 697, 726, 753, 791, 804, 806, 838, 916, 951, 975, 996, 1002, 1008, 1013, 1020, 1028, 1038, 1046, 1056, 1060, 1060]
```

2026-12-09 48 → 2027-01-02 1,060（+1,012）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `27c1ce713262` · [字段定义](../../DATASET.md)*
