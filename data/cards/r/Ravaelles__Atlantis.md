# Ravaelles/Atlantis

⭐ 61 · Java · MIT · 推送 2026-12-06 · [GitHub](https://github.com/Ravaelles/Atlantis) · 个人维护

**星际争霸 BroodWar AI bot 的 Java 框架**

基于 JBWAPI 2.1.0 的星际争霸 BroodWar bot Java 框架，封装了 bot 开发所需的底层代码：一键从 IDE 启动 Chaoslauncher 与游戏、自动修改 bwapi.ini、内置测试与测试地图。提供经济管理、探路与侦察敌方开局、对空/隐形单位的应对建造、单位微操管理器、自动扩张、局部交战胜率评估与撤退决策、可自定义建造顺序。支持三个种族但主要面向 Terran。README 声明项目已停止维护，后续方案为 EridanWave。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 JBWAPI 2.1.0，IDE 一键运行并自动启动 Chaoslauncher 与 StarCraft
- 自动修改 bwapi.ini，可从 AConfig 配置种族、敌方种族、地图与游戏类型
- 提供经济采集、建造分配、侦察探路、微操管理器与自动扩张等 bot 能力
- 评估局部交战单位胜率并在需要时撤退

## 适用场景

- 开发自己的星际争霸 BroodWar bot
- 在 AI 对战锦标赛（SSCAIT/Basil 榜）上提交 bot 参赛
- 作为学习游戏 AI bot 编程的代码基础

## 场景标签

 · 领域:游戏/游戏AI开发

## 证据(README 行号)

> L2: > This project is NO LONGER MAINTAINED and has been replaced by a follow-up approach, based on PurpleWave's code:
> L6: ...is an extensive Java framework based on JBWAPI 2.1.0
> L10: Atlantis wraps everything heavily, so you don't need to write yourself countless lines of tedious code that every b

## 星数曲线

```mermaid
xychart-beta
    title "Ravaelles/Atlantis 星数(近 2 点)"
    x-axis ["2026-11-11", "2026-12-10"]
    y-axis "stars" 60 --> 62
    line [61, 61]
```

2026-11-11 61 → 2026-12-10 61（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `a4b7d584fb33` · [字段定义](../../DATASET.md)*
