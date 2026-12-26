# microsoft/AsgardBench

⭐ 10 · Python · MIT · 推送 2026-11-01 · [GitHub](https://github.com/microsoft/AsgardBench) · [官网](https://microsoft.github.io/AsgardBench/) · 组织维护

**评测 VLM 在家庭具身任务上规划能力的基准**

AsgardBench 是微软发布的评测基准，衡量视觉语言模型作为具身智能体完成多步家务任务的能力：给定任务描述与自我中心视觉观察，模型须输出动作序列，系统通过目标检查自动判定成功。基准含 108 个任务实例（12 类任务、3 类场景），运行于 AI2-THOR。支持任意 OpenAI 兼容 API 端点，结果写入 JSON 并可生成 xlsx 报告，附带 Streamlit 查看器检视逐步执行轨迹与图像。需 uv、X11/Xvfb 渲染环境；方法学与消融细节见论文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 108 个任务实例，覆盖 12 类任务与 3 类场景（AI2-THOR）
- 自我中心视觉观察输入，基于目标检查的自动成功评估
- 兼容任意 OpenAI 兼容 API 端点（OpenAI/Azure/OpenRouter/vLLM 等）
- 提供报告生成与 Streamlit 执行轨迹查看器

## 适用场景

- 评测视觉语言模型在具身家务任务上的规划能力
- 对多个模型在统一测试集上比较成功率
- 通过执行日志逐步分析智能体失败原因

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: A benchmark for evaluating Vision-Language Models (VLMs) on embodied household tasks.
> L9: AsgardBench evaluates how well VLMs can act as embodied agents completing multi-step household tasks. Given a task d
> L12: - 🏠 108 task instances across 12 task types and 3 scene types in AI2-THOR

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/AsgardBench 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-26"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-23 10 → 2026-12-26 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `d0cdd2fab6e9` · [字段定义](../../DATASET.md)*
