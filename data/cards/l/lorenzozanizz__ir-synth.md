# lorenzozanizz/ir-synth

⭐ 14 · Python · MIT · 推送 2026-12-01 · [GitHub](https://github.com/lorenzozanizz/ir-synth) · [官网](https://lorenzozanizz.github.io/ir-synth/) · 个人维护

**为热成像 CV 模型生成合成红外训练数据的 Blender 插件**

基于 Blender 的附加组件，用于生成合成热成像图像：在 Blender 的 3D 场景之上叠加温度场与热辐射模拟，流程为设置初始温度分布（手动或脚本/热模拟/外部数据驱动）、可选配置发射率/环境湿度/环境温度、选择辐射发射模型（在物理精度与速度间取舍）、渲染输出模拟红外传感器捕获的带标注图像。无需真实热像仪或物理场景。文档与教程仍在建设中，渲染系统开发进行中，README 建议以项目站点文档为准。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 温度场驱动：手动赋值或由脚本、热模拟、外部数据集驱动
- 可选环境参数：逐材质/表面发射率、环境湿度与温度
- 多种辐射发射模型可在物理精度与速度间取舍
- Hooks 模块支持无头 Blender 场景中创建并渲染热成像配置

## 适用场景

- 为热像目标检测模型生成带标注的训练数据
- 无法获取真实热像仪时构建测试图像
- 通过 hooks 在无头渲染管线中批量生成热成像数据

## 场景标签

 · 领域:计算机视觉/合成数据

## 证据(README 行号)

> L7: IR-synth is a Blender add-on for generating synthetic thermal imagery. The goal is to make it easy to produce realis
> L9: Blender already gives the user a full 3D pipeline with geometry, materials, cameras, and rendering aspects. IR-synth
> L41: The module allows an external framework to alter its state through a set of standard hooks. With hooks, you can cre

## 星数曲线

```mermaid
xychart-beta
    title "lorenzozanizz/ir-synth 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-05", "2026-12-31"]
    y-axis "stars" 12 --> 15
    line [13, 14, 14]
```

2026-12-01 13 → 2026-12-31 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `922be68cc3a0` · [字段定义](../../DATASET.md)*
