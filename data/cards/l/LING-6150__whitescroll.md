# LING-6150/whitescroll

⭐ 43 · Python · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/LING-6150/whitescroll) · [官网](https://ling-6150.github.io/whitescroll/) · 组织维护 · 中文 README

**面向数学物理教学的交互式 AI 白板，用 Lean 4 校验计算**

WhiteScroll 是一个用于教与学的交互式白板：可暂停课程、提问、在板面上绘图或修改参数，由语言模型解读请求，Lean 4 定义规则校验所支持的计算、图表与编辑。预设课程离线可用，无需账号、模型或 API key；完整应用需自行启动服务器并选择托管模型服务。支持通过 MCP 客户端调用其工具，许可为 MIT + No Capture（MITNC-1.1）的自定义 source-available 许可，允许商用但有排除条款。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Lean 4 规则校验计算、图表与板面编辑，未解决的分歧会阻止结果输出
- 预设课程离线运行，无需账号、模型或 API key（Python 3.11+）
- 提供 MCP 客户端接入方式，可在不加载模型的情况下列出与调用工具
- 内置 Gauss 17 边形、Erdős 问题 846 等示范课程

## 适用场景

- 数学物理课堂中暂停讲解并向 AI 提问或操作图形
- 让学生动手构造几何图形并验证计算与证明
- 通过 MCP 客户端以编程方式编辑共享白板

## 场景标签

 · 领域:教育/STEM 教学工具

## 证据(README 行号)

> L3: WhiteScroll is an interactive AI whiteboard for teaching and learning. Pause a lesson, ask a question, draw on the b
> L36: The preset lessons work without an account, model or API key. With Python 3.11 or newer, run the following command 

## 星数曲线

```mermaid
xychart-beta
    title "LING-6150/whitescroll 星数(近 5 点)"
    x-axis ["2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 38
    line [5, 17, 25, 35, 35]
```

2026-12-28 5 → 2027-01-02 35（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `706e63e05eb6` · [字段定义](../../DATASET.md)*
