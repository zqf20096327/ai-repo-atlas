# dmeoli/BeerEX

⭐ 18 · CLIPS · MIT · 推送 2026-11-16 · [GitHub](https://github.com/dmeoli/BeerEX) · [官网](https://t.me/BeerEXpertBot) · 个人维护

**按口味与配餐推荐啤酒的 Telegram 规则专家系统**

基于 CLIPS 的规则式专家系统，以 Telegram bot、命令行 REPL 和 Web API 三种形态提供啤酒推荐。知识库从 CraftBeer.com 的 2017 啤酒风格学习指南与啤酒配餐课程材料提取，包含各风格 ABV/IBU/SRM 等数值区间、定性特征与官方配餐数据。支持运行时切换两种推理后端：MYCIN 式确定性因子与基于真实风格数据的模糊逻辑（依托自研 FuzzyCLIPS 纯 CLIPS 库）。每条推荐可解释推理依据，问答支持英/意双语。开发于巴里大学与比萨大学课程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 确定性因子（CF）与模糊逻辑双推理后端，运行时切换
- 从 CraftBeer 官方指南提取的知识库（ABV/IBU/SRM 数值区间与配餐）
- 每条推荐给出可解释的推理依据
- Telegram bot（每会话独立 CLIPS 环境）/CLI/Web API 三种入口

## 适用场景

- 按口味偏好和餐食获得啤酒风格推荐
- 了解推荐背后的规则推理过程
- 作为知识工程课程中专家系统实现的参考

## 场景标签

 · 领域:人工智能/专家系统

## 证据(README 行号)

> L10: **BeerEX** is a rule-based expert system, available as a Telegram bot,
> L11: that suggests a beer to drink according to your taste and meal. It reasons over a
> L27: - **Two reasoning backends, switchable at runtime** (`/cf` · `/fuzzy`):

## 星数曲线

```mermaid
xychart-beta
    title "dmeoli/BeerEX 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-11-23 18 → 2026-12-22 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `0381ff76b368` · [字段定义](../../DATASET.md)*
