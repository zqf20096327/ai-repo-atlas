# uclanlp/OpenVLHarness

⭐ 745 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/uclanlp/OpenVLHarness) · [官网](https://openvlharness.github.io/) · 组织维护

**为多模态大模型加装视觉工具调用与多模态记忆的研究框架**

论文 OpenVLHarness 的官方代码：在骨干多模态模型外围提供九种能力接口（定位、OCR、深度估计、图像/网页搜索、Python 编码代理等）与全程可寻址的多模态记忆（图像、框、掩码、深度图、网页引用），模型通过原生工具调用选择工具并编写代码处理中间证据，无需微调骨干权重。附带 22 个基准的评测层与预设配置，支持 GPT、Kimi、Qwen3-VL 等多个骨干。安装需 Python 3.10+，感知工具以独立 GPU 服务运行，搜索依赖付费 Serper API。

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

- 九种能力接口与多模态记忆：图像、框、掩码、深度图、网页引用全程可寻址
- training-free：通过原生工具调用使用骨干现有权重，不进行微调
- Python 编码代理在独立上下文中对存储的工具结果进行计算
- 评测层支持 22 个基准，提供七个骨干的预设配置

## 适用场景

- 让本地或 API 多模态模型执行定位、深度估计、网页验证等多步视觉任务
- 在视觉问答与幻觉基准上评测带工具的模型表现
- 按性能/成本/延迟偏好自定义能力组合与后端模型

## 场景标签

`多模态` `模型评测` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L19:  Teach any MLLM to think and code in visual space with precise multimodal evidence
> L49: - **Training-free.** Works with the backbone's existing weights through native
> L58: The model chooses tools, inspects their evidence, and continues until it can answer.

## 星数曲线

```mermaid
xychart-beta
    title "uclanlp/OpenVLHarness 星数(近 24 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09"]
    y-axis "stars" 419 --> 774
    line [448, 455, 473, 483, 498, 512, 524, 536, 549, 552, 555, 557, 563, 573, 628, 655, 685, 711, 727, 739, 740, 741, 745, 745]
```

2026-11-10 448 → 2026-12-09 745（+297）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `d10cef51c4b2` · [字段定义](../../DATASET.md)*
