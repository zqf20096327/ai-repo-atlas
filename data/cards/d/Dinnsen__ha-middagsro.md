# Dinnsen/ha-middagsro

⭐ 16 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Dinnsen/ha-middagsro) · 个人维护

**丹麦超市周餐计划 Home Assistant 集成：按促销选菜并生成购物清单**

Home Assistant 集成（HACS 安装），基于真实菜谱与商家促销为家庭规划一周晚餐，换算人数份量，检查过敏原，将购物清单发送到 REMA 1000 应用或 BilkaToGo 购物车。支持 REMA 1000、Bilka、Nemlig.com 等 16 家丹麦连锁。可用 Home Assistant 中配置的 AI Task（Gemini/OpenAI/Anthropic）在菜谱中挑选，也可按用户规则无 AI 运行；规则由集成自行校验。面板与餐单为丹麦语，仅供丹麦个人使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 从真实菜谱生成周餐计划，AI 仅负责挑选，规则由集成校验
- 支持 16 家丹麦连锁商店，REMA 与 BilkaToGo 清单直连
- 全程过敏原检查，含过敏原的条目需用户确认才发送
- 3,309 项自动化测试与家庭模拟流程

## 适用场景

- 根据每周促销为家庭计划一周晚餐并控制预算
- 自动把购物清单发到商店应用
- 为有过敏成员的家庭过滤不安全食材
- 在厨房屏幕上展示菜谱与步骤

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L18: **Middagsro** (Danish for *dinner calm*) plans the week's dinners from **real recipes and the shop's offers**,
> L97: - **Real recipes only.** The plan is made from recipes Middagsro can read: your recipe collection, REMA 1000's own 
> L98: - **Works without AI.** With no AI, or when it doesn't answer, answers late or answers nonsense, the plan is made b

## 星数曲线

```mermaid
xychart-beta
    title "Dinnsen/ha-middagsro 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-18", "2027-01-01"]
    y-axis "stars" 14 --> 17
    line [15, 16, 16]
```

2026-12-03 15 → 2027-01-01 16（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `4fa59b8354a1` · [字段定义](../../DATASET.md)*
