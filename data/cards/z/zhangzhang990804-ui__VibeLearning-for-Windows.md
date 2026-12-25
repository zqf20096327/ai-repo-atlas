# zhangzhang990804-ui/VibeLearning-for-Windows

⭐ 3 · HTML · MIT · 推送 2026-12-08 · [GitHub](https://github.com/zhangzhang990804-ui/VibeLearning-for-Windows) · 个人维护 · 中文 README

**一句话提问、AI 边讲边画 SVG 图解的学习工具 Windows 打包版**

基于 Tasihi89/vibe-learning（MIT）改写的 Windows 打包版：写一句话提问，AI 在讲解的同时生成 SVG 图示，分页呈现变化过程，支持选中片段追问、复述检验理解、学习记录与目录/地图导航。Mac 版依赖本机 Claude Code；此仓库的 Windows 版自带 Node 运行时，解压后运行 setup.bat、填入 DeepSeek API Key 即可在浏览器使用，学习记录存于本机数据目录，页面与回答为中文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个回答配 AI 生成的 SVG 图，术语旁附大白话注释
- Windows 包自带 Node 运行时，无需另装 Node 或 Claude Code
- 选中未懂片段追问，复述由 AI 作图对比纠错
- AI 后端由 Claude Code 改为 DeepSeek HTTP 接口

## 适用场景

- 用一句话提问的方式学习新概念并看图理解
- 给自己的讲解复述打分，找出理解偏差
- 离线本机保存学习记录的个人学习工具

## 场景标签

 · 领域:教育/学习工具

## 证据(README 行号)

> L3: 想学什么，写一句话。AI 回答你的时候，会一边讲一边把背后的道理画成一张图：有哪几样东西、它们怎么连、背后是哪条规律。看懂了图，你就能自己往下推。
> L47: Mac 用户的装法见上面。Windows 上有一个打包版：程序和一个 Windows 版 Node 一起装进压缩包，不用装 Node、不用装 Claude Code，AI 走 DeepSeek 的接口。
> L49: **装**：把压缩包整个解压到任意文件夹 → 双击 `setup.bat`（中文名 `安装.bat` 是同一个东西）→ 粘一把 DeepSeek 的 `sk-` API Key（在 https://platform.deepsee

## 星数曲线

```mermaid
xychart-beta
    title "zhangzhang990804-ui/VibeLearning-for-Windows 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-24 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `bfbc86a6ee2f` · [字段定义](../../DATASET.md)*
