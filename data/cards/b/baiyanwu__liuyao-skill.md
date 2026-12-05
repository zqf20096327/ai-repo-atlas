# baiyanwu/liuyao-skill

⭐ 11 · Python · MIT · 推送 2026-10-21 · [GitHub](https://github.com/baiyanwu/liuyao-skill) · 个人维护 · 中文 README

**AI Agent 可用的六爻纳甲排盘脚本与技能**

基于京房八宫体系的传统六爻（纳甲筮法）Skill：Python 脚本实现起卦、纳甲、装六亲、安六神、定世应、查空亡月破、变卦八步流程，提供简略与完整两种输出模式，每次起卦自动保存 JSON 记录。可作为命令行独立运行（纯标准库、Python 3.6+），也可复制到 ~/.hermes/skills/ 目录集成进 Hermes Agent Skill 体系。数据来源标注为惠栋《易汉学》与京房易传。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 完整八步排盘流程：起卦→纳甲→六亲→六神→世应→空亡月破→变卦
- 简略/完整两种输出模式，完整模式展示全部推导过程
- 复制到 ~/.hermes/skills/ 即可注册为 Hermes Agent Skill
- 纯 Python 标准库实现，无第三方依赖

## 适用场景

- 通过 AI Agent 进行六爻起卦与排盘
- 查阅京房八宫纳甲规则与装卦表
- 学习和验证六爻纳甲的逐步推导过程

## 场景标签

 · 领域:传统文化/占卜工具

## 证据(README 行号)

> L3: 传统六爻（纳甲筮法）完整流程的 AI Agent Skill，基于京房八宫体系。
> L46: 本项目兼容 Hermes Agent 的 Skill 体系。将整个目录复制到 `~/.hermes/skills/六爻占卜/` 即可自动注册。

## 星数曲线

```mermaid
xychart-beta
    title "baiyanwu/liuyao-skill 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-05"]
    y-axis "stars" 10 --> 12
    line [11, 11]
```

2026-12-02 11 → 2026-12-05 11（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `3e38f2eeefc4` · [字段定义](../../DATASET.md)*
