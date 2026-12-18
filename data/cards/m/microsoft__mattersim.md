# microsoft/mattersim

⭐ 618 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/microsoft/mattersim) · [官网](https://microsoft.github.io/mattersim/) · 组织维护

**面向材料研究者跨元素/温度/压力的深度学习原子模拟模型**

微软开源的深度学习原子模型，可在宽泛的元素、温度与压力范围内执行原子模拟。基于 M3GNet 架构提供两个预训练 checkpoint（1M 快速版与 5M 高精度版），以 ASE calculator 形式接入 Python 工作流，支持加载自定义 checkpoint、在自定义数据集上微调，并提供声子、热输运、Materials Project 查询等可选工作流 extras。仅针对体相材料模拟，表面/界面场景官方声明需谨慎并建议微调。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两个 MatterSim-v1 预训练模型（1M/5M checkpoint，可切换 load_path）
- ASE calculator 形式接入，支持 torchrun 微调脚本
- extras 提供声子、热输运、Materials Project 可选工作流
- macOS Apple Silicon 上建议使用 CPU 设备以避免 MPS 数值不稳定

## 适用场景

- 对体相材料做跨元素、跨温度压力的原子模拟
- 在自己的数据集上微调预训练力场模型
- 用 phonopy/phono3py 工作流计算声子与热输运性质
- 结合 Materials Project 查找结构并做后续计算

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L7: MatterSim is a deep learning atomistic model across elements, temperatures and pressures.
> L73: We currently offer two pre-trained **MatterSim-v1** models based on the **M3GNet** architecture in the pretrained_m

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/mattersim 星数(近 13 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-29", "2026-12-02", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-18"]
    y-axis "stars" 609 --> 619
    line [610, 611, 612, 613, 615, 616, 615, 616, 617, 616, 617, 618, 618]
```

2026-11-19 610 → 2026-12-18 618（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `b1c3466f71d3` · [字段定义](../../DATASET.md)*
