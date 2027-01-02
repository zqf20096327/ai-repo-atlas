# SikamikanikoBG/patzer

⭐ 134 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/SikamikanikoBG/patzer) · [官网](https://sikamikanikobg.github.io/patzer/) · 个人维护

**自托管国际象棋平台：对局复盘、对战与 AI 教练**

以单个 Docker 容器自托管的开源国际象棋平台，覆盖 Chess.com/Lichess 式工作流：导入公开对局后用内置 Stockfish 做逐步分类复盘（准确率、估算 Elo、评估曲线、关键时刻），提供 15 个带等级的机器人对战、同服实时 PvP、4,000 道谜题、71 节交互课程与开局训练器。AI 教练指向用户自己的 Ollama/LM Studio/vLLM 主机，引擎事实在服务端计算，教练只负责讲解。面向家庭多用户场景，含儿童模式与九种语言界面。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Game Review：Stockfish 逐步分类、准确率、估算 Elo、评估曲线与关键局面
- AI 教练接入自托管 Ollama/LM Studio/vLLM，教练不分析棋、引擎事实由服务端计算以抑制幻觉
- 单容器运行于树莓派/NAS/旧笔记本，无云端依赖与遥测
- 家庭多用户与儿童模式：blunder 警告、儿童课程地图、按档案语言

## 适用场景

- 在家自托管一个私有棋类网站，导入 Chess.com/Lichess 对局做复盘
- 用本地大模型给孩子讲解失误但不泄露答案
- 家庭成员间实时对战并追踪等级曲线与开局统计
- 赛前查对手 Chess.com/Lichess 数据并生成模仿其风格的机器人练习

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L146: > **What works without any extras:** play vs Stockfish, play vs friend on the same server,
> L150: > **What needs an LLM:** the AI Coach commentary voice. Until you point Patzer at an Ollama, LM Studio or

## 星数曲线

```mermaid
xychart-beta
    title "SikamikanikoBG/patzer 星数(近 22 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 83 --> 136
    line [87, 88, 91, 93, 94, 97, 98, 100, 102, 103, 105, 109, 110, 111, 117, 120, 122, 125, 128, 130, 132, 132]
```

2026-12-04 87 → 2027-01-02 132（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `e0269074e9d0` · [字段定义](../../DATASET.md)*
