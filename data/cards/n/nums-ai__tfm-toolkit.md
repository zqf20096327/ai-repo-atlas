# nums-ai/tfm-toolkit

⭐ 4 · Python · 推送 2026-12-17 · [GitHub](https://github.com/nums-ai/tfm-toolkit) · 组织维护

**为 AI agent 与研究者提供表格基础模型的上下文工程与可解释性工具包**

面向表格基础模型（Tabular Foundation Model）的实验性 Python 工具包，支持从带标签数据中为每条查询选择上下文行（Context Engineering），并在同一预测运行上进行三类分析：特征效应、上下文效应与反事实搜索。提供 Python API（Predictor、NearestContext 等）、agent 工具调用示例与交互式 dashboard；可选安装 Causilo 后端实现本地推理，首次使用时下载 checkpoint。README 明确标注仓库为实验状态，API 与结果可能变更，示例使用合成数据可离线运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 按查询选择上下文行的 Context Engineering 流程
- 特征效应、上下文效应与反事实三类可解释性分析
- agent 工具调用契约与离线示例
- 可选 Causilo 后端支持本地推理

## 适用场景

- 为表格基础模型研究选择预测上下文
- 分析表格模型预测的输入贡献与上下文影响
- 搜索能达到目标预测的输入编辑方案
- 在 agent 中以工具调用方式操作表格模型

## 场景标签

`数据分析` `科研工具` · 领域:效率与自动化

## 证据(README 行号)

> L8: TFM Toolkit helps researchers and AI agents choose which labeled rows a
> L16:     B --> C[TFM Prediction]
> L22: The three analyses start from the same prediction run and the context it used.

## 星数曲线

```mermaid
xychart-beta
    title "nums-ai/tfm-toolkit 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-19"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-18 4 → 2026-12-19 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `5beb554cf70d` · [字段定义](../../DATASET.md)*
