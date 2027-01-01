# Jabbo16/Ecgberht

⭐ 27 · Java · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Jabbo16/Ecgberht) · 个人维护

**Java 编写的 StarCraft: Brood War 游戏 AI bot**

基于 BWAPI4J/BWAPI 4.4.0 框架的 StarCraft: Brood War AI，用 Java 编写，参与 SSCAIT 与 BASIL 天梯。仅完整支持 Terran 种族，可执行多种以机枪兵+医疗兵为核心的 Bio 打法策略；使用 UCB-1 算法根据对手对局历史学习选策略，并用高斯均值漂移聚类做模拟。通过 config.json 配置调试项与音效；经 Gradle wrapper 构建 fatjar，需 JDK 8 运行，CherryVis 追踪在 Windows 上需 32 位 Java 8。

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

- UCB-1 算法依据对手历史学习策略选择
- 高斯均值漂移聚类（GMS）用于模拟
- 仅完整支持 Terran，主打 Bio 打法并可混编机械单位
- config.json 可配置调试选项与音效开关

## 适用场景

- 参加 SSCAIT / BASIL 星际争霸 bot 天梯
- 研究 bot 策略学习与对战模拟机制
- 作为 BWAPI Java 生态的构建运行参考

## 场景标签

 · 领域:游戏 AI/bot

## 证据(README 行号)

> L7: Ecgberht is a `Starcraft: Brood War` AI written in Java.
> L25: * Implements UCB-1 algorithm for learning best strategy to pick depending of opponent game history.
> L34: * JDK 8 (Java Development Kit)

## 星数曲线

```mermaid
xychart-beta
    title "Jabbo16/Ecgberht 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 26 --> 28
    line [27, 27]
```

2026-12-03 27 → 2027-01-01 27（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `4a6df955386e` · [字段定义](../../DATASET.md)*
