# MaMali-c/HeatTwin-AI-Pro

⭐ 3 · Python · 推送 2026-12-13 · [GitHub](https://github.com/MaMali-c/HeatTwin-AI-Pro) · 个人维护

**面向化工工程师的壳管式换热器 3D 研究与仿真工作台**

一个在浏览器中运行的壳管式换热器研究工具：提供 3D 装配视图与虚拟探针、热力额定计算（CoolProp HEOS 水物性 + Bell–Delaware 壳侧模型）、压降水力学、PI/PID/MPC 控制对比、结垢阻力情景与设计优化。内置由 512 组物理仿真训练的代理模型并给出误差与物理回退机制，结果可溯源到输入、模型版本与证据登记。提供离线录制演示（dist/HeatTwin.html）与 Python 计算后端；Windows 原生验收未完成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 3D 透明装配视图与热力/水力额定计算（Bell–Delaware、 effectiveness–NTU、IF97）
- 开环/PI/PID/MPC 控制轨迹对比（150 s 记录研究）
- 512 组仿真训练的代理模型，附逐输出误差与物理回退
- 证据登记：内部验证、文献对比（85 管案例比值 0.8772 vs 0.8952）与开放项

## 适用场景

- 课堂或汇报中离线演示换热器额定计算流程
- 对比不同控制器在进口阶跃下的响应
- 施加结垢阻力评估热负荷损失情景
- 在约束范围内优化管数与壳侧水流量

## 场景标签

 · 领域:化工/过程仿真

## 证据(README 行号)

> L5: **What happens to heat duty and pressure drop when you change the tube bundle or water flow?** Inspect a shell-and-t
> L41: |Fouling, ML and optimization|Apply a resistance, request a surrogate prediction or vary a feasible design. Inspect
> L72: *The reference for each prediction is a physics calculation. The hybrid learned from 512 accepted simulations. On 1

## 星数曲线

```mermaid
xychart-beta
    title "MaMali-c/HeatTwin-AI-Pro 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-30"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-28 3 → 2026-12-30 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `e4092cdf0c81` · [字段定义](../../DATASET.md)*
