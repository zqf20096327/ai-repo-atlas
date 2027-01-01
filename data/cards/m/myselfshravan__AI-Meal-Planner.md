# myselfshravan/AI-Meal-Planner

⭐ 59 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/myselfshravan/AI-Meal-Planner) · [官网](https://ai-meal-planner.streamlit.app) · 个人维护

**按个人热量需求生成个性化三餐计划的 AI 应用**

基于 Streamlit 的膳食规划应用：用户输入年龄、身高、体重、性别（公制/英制），用 Mifflin-St Jeor 公式计算每日热量，按早/午/晚拆分目标，以 0/1 背包动态规划从 85 种食材中精确选出热量组合（排除过敏与忌口），再由 Groq 上的 Llama-3.3 70B 将每种食材篮生成为带描述和营养说明的菜名。热量数值全部由确定性算法计算，模型仅负责菜品创意；本地无 key 时仍可计算热量目标与食材篮。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 0/1 背包算法精确匹配三餐热量目标，排除过敏/忌口食材
- Groq 托管的 Llama-3.3 70B 生成菜名、描述与营养说明
- planner.py 纯 Python 无网络依赖，24 个端到端测试
- 支持公制与英制输入，无 key 时热量计算仍可用

## 适用场景

- 根据个人身体数据生成一整天的三餐计划
- 在过敏或饮食限制下筛选合适的食材组合
- 让 AI 把热量精确的食材清单变成可执行的菜谱

## 场景标签

 · 领域:健康/生活工具

## 证据(README 行号)

> L17: 1. You enter age, height, weight and gender, in **metric or imperial**.
> L20: 4. For each meal, a **0/1 knapsack** picks the ingredient basket that gets closest to the target without going over
> L21: 5. **Llama-3.3 70B on Groq** turns each basket into a named dish with a short description and nutrition notes, in a

## 星数曲线

```mermaid
xychart-beta
    title "myselfshravan/AI-Meal-Planner 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-30", "2027-01-01"]
    y-axis "stars" 57 --> 60
    line [58, 59, 59]
```

2026-12-21 58 → 2027-01-01 59（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `72b7ba0944fe` · [字段定义](../../DATASET.md)*
