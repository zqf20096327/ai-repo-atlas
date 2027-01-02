# thuemah/heating_analytics

⭐ 17 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/thuemah/heating_analytics) · 个人维护

**为 Home Assistant 学习家庭热特性并预测采暖能耗的集成**

一个 Home Assistant 自定义集成，持续学习室外条件（温度、风速、日照）与采暖/制冷能耗的关系，据此预测期望能耗并与实际用量对比，提示偏差（如开窗散热）。提供三种学习模式（逐小时 Track A、每日 Track B、MPC 合成基线 Track C）、多区域跟踪、CSV 历史导入、校准服务与 Plotly 仪表盘模板。它是前馈引擎，只产出诊断与预测，不直接控制采暖设备；模型需 7-14 天数据完成校准。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于天气预报预测期望能耗并实时对比实际用量
- 三种学习模式：逐小时学习、每日学习、MPC 合成基线
- 隔离壁炉等辅助热源的真实节能贡献
- CSV 历史数据导入可即时完成模型训练

## 适用场景

- 检测开窗导致的采暖能耗浪费
- 量化壁炉或空间加热器的实际节能量
- 获取逐小时及 7 天的能耗预测仪表盘
- 多区域分别跟踪房间采暖效率

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L11: Your heating and cooling systems consume energy every day, but how do you know if they are working efficiently? Thi
> L163: - **Thermodynamic Baseline Engine (Track C):** For systems with Model Predictive Control (MPC) load-shifting via `

## 星数曲线

```mermaid
xychart-beta
    title "thuemah/heating_analytics 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-09", "2027-01-02"]
    y-axis "stars" 15 --> 18
    line [16, 17, 17]
```

2026-12-03 16 → 2027-01-02 17（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `16f64d1f7742` · [字段定义](../../DATASET.md)*
