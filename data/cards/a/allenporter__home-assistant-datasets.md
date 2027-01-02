# allenporter/home-assistant-datasets

⭐ 295 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/allenporter/home-assistant-datasets) · [官网](https://allenporter.github.io/home-assistant-datasets) · 个人维护

**为 Home Assistant 场景评测 AI 模型的数据集集合**

围绕 Home Assistant 的模型评测数据集与评测流程：通过 LLM 生成合成家庭数据，载入 Home Assistant 并驱动设备状态变化，配合对话 agent 收集模型输出（如工具调用），再与 ground truth 对比或由人工标注，并以排行榜跟踪不同模型、提示词、工具与 RAG 配置的改进。评测用 pytest 运行，数据生成用 Jupyter notebooks，附带 assist、assist-mini、questions、intents、automations 等多个数据集。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 合成数据生成→载入 Home Assistant→收集模型输出→评估→可视化的完整流程
- 评测通过 pytest 与任意对话 agent（OpenAI、Google、自定义组件）配合运行
- 包含 assist、assist-mini、questions、intents、automations 等多个数据集
- 支持零样本蓝图与自动化创建的离线评测（Software Engineer Benchmark 风格）

## 适用场景

- 评测不同 LLM 在 Home Assistant 语音/意图动作上的表现
- 为小型模型挑选难度较低的任务集做基准测试
- 参与 leaderboard 对比模型、提示词与工具配置的效果

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: This package is a collection of datasets for evaluating AI Models in the context
> L48: Model evaluation is currently performed with pytest, Synthetic Home, and any conversation agent (OpenAI, Google, cu

## 星数曲线

```mermaid
xychart-beta
    title "allenporter/home-assistant-datasets 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-18", "2026-12-22", "2026-12-27", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 285 --> 295
    line [286, 287, 288, 289, 291, 292, 294, 294]
```

2026-12-04 286 → 2027-01-02 294（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `8a73d691250a` · [字段定义](../../DATASET.md)*
