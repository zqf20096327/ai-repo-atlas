# TheAndreyZakharov/COMPASS-AI

⭐ 13 · Python · Apache-2.0 · 推送 2026-07-13 · [GitHub](https://github.com/TheAndreyZakharov/COMPASS-AI) · 个人维护

**面向团队 lead 的本地任务分配推荐系统，含模型训练与解释**

本地运行的 AI 任务分配系统，含两层产品：Sandbox 浏览器应用（合成数据生成、数据集查看、六个模型训练与对比、ONNX 导出、推荐测试、Kanban 实验、报告）与 Plane 项目管理集成层。核心为 TaskEmployeeMatchingNet 神经匹配模型，预测任务-员工配对的成功概率，输出带分数、风险与工作量的候选排名，俄语解释由本地 Ollama 的 qwen2.5:1.5b-instruct 生成。通过 bash 脚本或 VS Code 任务启动本地服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六种可训练对比的匹配模型（规则基线至 torch_mlp）
- 本地 LLM 生成俄语推荐解释（Ollama + qwen2.5:1.5b-instruct）
- 支持 ONNX 模型导出与训练会话管理
- Kanban Lab 在数据副本上隔离实验，不改动原数据集

## 适用场景

- 为团队任务自动生成候选人排名与匹配解释
- 在合成数据上研究任务-员工匹配模型的公平性与可解释性
- 将分配逻辑接入 Plane 项目管理系统
- 通过 Kanban 板测试不同人员配置下的推荐结果

## 场景标签

`推荐系统` `模型训练` · 领域:学习与行业

## 证据(README 行号)

> L12: COMPASS AI is a local AI system for task assignment by employee competencies, workload, delivery risk and developme
> L49: - local LLM explanations through Ollama and Qwen;
> L57: The original project direction is a `TaskEmployeeMatchingNet` neural matching model that predicts the probability o

## 星数曲线

```mermaid
xychart-beta
    title "TheAndreyZakharov/COMPASS-AI 星数(近 3 点)"
    x-axis ["2026-12-07", "2026-12-18", "2026-12-22"]
    y-axis "stars" 11 --> 14
    line [12, 13, 13]
```

2026-12-07 12 → 2026-12-22 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `156af18f33ec` · [字段定义](../../DATASET.md)*
