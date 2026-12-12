# gugujiao953-ship-it/banbu-gomoku

⭐ 10 · TypeScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/gugujiao953-ship-it/banbu-gomoku) · [官网](https://gugujiao953-ship-it.github.io/banbu-gomoku/) · 个人维护 · 中文 README

**五子棋/连珠爱好者的移动优先打谱、做题与本地 AI 分析工具**

覆盖五子棋/连珠打谱、读谱、做题训练、人机对弈与棋谱库管理的跨端应用：网页版为 PWA（含 iOS，离线可用），Android 用 Capacitor 打包。AI 引擎 Rapfi 与 KataGo 全部在设备本地运行，离线可分析；提供 VCF 搜索与可解释候选排序，AI 不可用时回退自研搜索并标注。支持 SGF/LIB/JSON 等多格式导入导出、图片识谱、17 个内置题库约 6,367 道题。Android 构建需 JDK 21 与 Android SDK。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 AI 引擎（Rapfi/KataGo）设备端运行，离线可分析
- PWA + Android（Capacitor）多端，离线优先
- 多格式棋谱导入导出：SGF、RenLib LIB（WASM 核心）、JSON、坐标文本等
- 内置 17 个题库约 6,367 道题与图片识谱功能

## 适用场景

- 在手机上复盘五子棋/连珠棋谱并做本地 AI 分析
- 离线做题训练，导入开宝兼容题集
- 管理本地棋谱库，导入 RenLib/SGF 等多格式棋谱
- 与本地引擎进行人机对弈并练习开局规则

## 场景标签

 · 领域:棋类/游戏工具

## 证据(README 行号)

> L7: 移动优先的五子棋 / 连珠打谱、读谱、做题与题库工具：共享核心用 React + TypeScript，网页版是 PWA（离线可用、含 iOS），Android 应用用 Capacitor 打包；本地 AI 引擎（Rapfi / K
> L66: - AI 思考：本地 Rapfi 分析推荐落点、胜率、主变化与 Top-3 候选；Rapfi 不可用时先重试再回退自研搜索并明确标注，不伪造胜率
> L160: > 这是一个 Vibecoding 的产物，也是一款永久免费、开放源代码的软件。希望它能让手机打谱和做题更方便；如果你也做五子棋工具，欢迎互相借鉴。

## 星数曲线

```mermaid
xychart-beta
    title "gugujiao953-ship-it/banbu-gomoku 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-12"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-03 10 → 2026-12-12 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `8219e1546dda` · [字段定义](../../DATASET.md)*
