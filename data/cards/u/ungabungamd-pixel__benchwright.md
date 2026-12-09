# ungabungamd-pixel/benchwright

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/ungabungamd-pixel/benchwright) · 个人维护

**一句话描述硬件项目，本地生成可核验的 CAD/接线/固件/清单设计包**

开源硬件项目设计器：从一句自然语言需求出发，推导需求、拆分功能块、用 engcalc 的 862 个工程计算器完成选型计算，为每个外购件实时查找在售商品，用 CadQuery 绘制打印件、规划接线、生成固件（微控制器草图或 ArduPilot/Betaflight 配置）并输出含 PDF 构建书、CAD 文件、BOM 与验证记录的设计包。所有模型调用通过本机 Lemonade 服务器完成，输出以严格 JSON 经过规则门校验。需 Python 3.11-3.14 与 Lemonade Server，测试覆盖低至 4B 参数、8 GB VRAM 的模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型规划、计算器计算：所有数值来自带公式与来源引用的 engcalc（862 个计算器、125 个参考表）
- 每个外购件实时查找在售listing并标注规格出处，非内置零件目录
- 输出含构建书 PDF、STEP/STL CAD、接线图、固件、bom.csv 与逐阶段验证记录
- 经 Lemonade 路由调用多角色模型（视觉打分、代码、机械 CAD），提供 MCP 服务器扩展

## 适用场景

- 一句话生成自行车挂钩、相机滑轨、气象站等自制硬件的完整可构建方案
- 无人机/飞行器设计自动产出 ArduPilot 参数或 Betaflight 配置
- 为开源硬件项目生成带成本与规格出处的物料清单与构建步骤书

## 场景标签

`编码 Agent` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L7: Benchwright is an open-source hardware project designer. From a plain-English request it works out the requirements,
> L10: Every model runs locally through one Lemonade server, and every calculated value comes
> L13: Tested down to 4B parameter models, and fits on GPUs with as little as 8 GB of VRAM.

## 星数曲线

```mermaid
xychart-beta
    title "ungabungamd-pixel/benchwright 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-09"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-05 3 → 2026-12-09 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `8913f7dc1a19` · [字段定义](../../DATASET.md)*
