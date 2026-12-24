# uclanlp/OpenVLHarness

⭐ 732 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/uclanlp/OpenVLHarness) · [官网](https://openvlharness.github.io/) · 组织维护

**让多模态大模型通过工具调用与多模态记忆回答视觉问题的 agent 框架**

面向研究的视觉 agent 框架（ICLR 2027 论文官方代码）：为任意多模态大模型提供九项任务级能力接口（视觉定位、OCR、深度估计、缩放、网页/图像搜索、Python 编码代理等），配合贯穿整个问题的多模态记忆（图像、框、掩码、深度图、网页引用）逐步组合证据直至作答，全程无需微调。提供七个骨干模型的预设配置、工具路由服务与评测层（eval extra），支持本地或 API 端点模型，依赖 Serper 搜索 API 与 GPU 感知工具服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 九项能力接口：视觉定位、OCR、深度估计、相机轨迹、搜索、编码代理等
- 多模态记忆使图像、框、掩码、深度图与网页引用全程可寻址
- 训练自由，通过原生工具调用使用骨干模型现有权重
- 含评测层（benchmark 加载器、judges、runner）覆盖 22 个基准

## 适用场景

- 在 22 个视觉问答/多模态基准上评估带工具的 agent 性能
- 让本地 Qwen3-VL 或 API 端的 GPT/Kimi 模型获得视觉工具调用能力
- 复现论文中带多模态证据的 agentic 推理轨迹

## 场景标签

`Agent 框架` `模型评测` `多模态` · 领域:Agent 开发

## 证据(README 行号)

> L20:  Teach any MLLM to think and code in visual space with precise multimodal evidence
> L52: - **Training-free.** Works with the backbone's existing weights through native
> L110: ## 🛠️ Installation

## 星数曲线

```mermaid
xychart-beta
    title "uclanlp/OpenVLHarness 星数(近 19 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 556 --> 767
    line [573, 628, 655, 685, 711, 727, 739, 740, 741, 745, 748, 750, 721, 723, 725, 709, 713, 722, 726]
```

2026-11-25 573 → 2026-12-24 726（+153）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `93b51ed9eae8` · [字段定义](../../DATASET.md)*
