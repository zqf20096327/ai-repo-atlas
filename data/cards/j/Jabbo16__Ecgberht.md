# Jabbo16/Ecgberht

⭐ 27 · Java · MIT · 推送 2026-12-17 · [GitHub](https://github.com/Jabbo16/Ecgberht) · 个人维护

**Java 编写的星际争霸：母巢之战游戏 AI bot**

基于 BWAPI4J 框架的星际争霸：母巢之战 AI，使用 Java 编写，参与 SSCAIT 与 BASIL 天梯。功能上只完善支持 Terran 种族，可执行多种以生化单位（机枪兵+医疗兵）为主的策略；通过 UCB-1 算法根据对手历史对局学习策略选择，用高斯均值漂移聚类做模拟，并支持 config.json 配置调试选项与音效。需 32 位 JDK8，通过自带 Gradle wrapper 构建出 jar 后以 32 位 java.exe 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- UCB-1 算法根据对手历史学习策略选择
- GMS 聚类用于模拟
- config.json 可配置调试选项与声音开关
- 通过 Gradle wrapper 构建 fatjar，无需额外依赖

## 适用场景

- 在 SSCAIT/BASIL 天梯上运行 bot 对战
- 作为 BWAPI4J 项目的参考实现阅读源码
- 调试和扩展 Terran 策略逻辑

## 场景标签

 · 领域:游戏 AI

## 证据(README 行号)

> L7: Ecgberht is a `Starcraft: Brood War` AI written in Java.
> L25: * Implements UCB-1 algorithm for learning best strategy to pick depending of opponent game history.

## 星数曲线

```mermaid
xychart-beta
    title "Jabbo16/Ecgberht 星数(近 2 点)"
    x-axis ["2026-11-20", "2026-12-19"]
    y-axis "stars" 26 --> 28
    line [27, 27]
```

2026-11-20 27 → 2026-12-19 27（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `84b29e1dc55f` · [字段定义](../../DATASET.md)*
