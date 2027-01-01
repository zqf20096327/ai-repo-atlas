# ishaan-kumar0/circuitgen

⭐ 3 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/ishaan-kumar0/circuitgen) · [官网](https://ishaan-kumar0.github.io/circuitgen/) · 个人维护

**从文本描述或网表生成电路原理图的 Python 库与 CLI**

CircuitGen 提供 Python 库与交互式终端命令：可从自然语言描述生成电路（需配置 AI provider 与模型），也可从 JSON 网表离线完成元件布局、布线、渲染、电气规则检查（ERC）与物料清单生成；支持导出 SVG/PNG/PDF、JSON、KiCad 与 SPICE 格式。安装方式包括 pip、pipx、uv 与独立 CLI 安装包；桌面工作台应用仍在开发中，可从源码以可编辑安装方式运行。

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

- 自然语言生成电路与基于 AI provider 的网表修改建议
- 离线网表工具：渲染、ERC 检查、物料清单，无需 API key
- 导出 SVG/PNG/PDF、KiCad、SPICE 多种格式
- 交互式 CLI 与开发中的桌面工作台（网表与原理图并排编辑）

## 适用场景

- 从文字描述直接生成电路原理图
- 离线渲染 JSON 网表并做电气规则检查
- 把网表导出为 KiCad 或 SPICE 供后续编辑和仿真
- 脚本中调用库生成原理图或网表

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L13: CircuitGen is a Python library and CLI for generating circuit schematics from text descriptions or netlists.
> L21:  > Generate a circuit from a description or ask an AI provider to propose edits to an existing netlist.
> L119: This example works offline. To create a schematic from text, use `generate()` with a configured provider and model

## 星数曲线

```mermaid
xychart-beta
    title "ishaan-kumar0/circuitgen 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-31 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `88d9400b0ff2` · [字段定义](../../DATASET.md)*
