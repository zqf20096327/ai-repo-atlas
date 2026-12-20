# uclanlp/OpenVLHarness

⭐ 709 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/uclanlp/OpenVLHarness) · [官网](https://openvlharness.github.io/) · 组织维护

**面向科研的可视化 Agent 工具框架：为 MLLM 提供九类视觉工具与多模态记忆**

ICLR 论文配套代码，实现一个视觉 Agent 框架：模型通过原生工具调用选择九项能力（视觉定位、OCR、深度估计、缩放、网页/图像搜索、网页访问、Python 编码），中间产物（图像、框、掩码、深度图、网页引用）在整道题内保持可寻址，编码 Agent 在独立上下文中对存储结果做计算。免训练，不改骨干权重；支持 Qwen3-VL、GPT-5/6、Kimi K3 等骨干，并提供 22 个基准的评测层（eval extra）。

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

- 九项任务级能力接口，默认后端含 SAM 3、PaddleOCR-VL、Depth Anything 3、Serper 搜索
- 多模态记忆使图像/框/掩码/深度图/网页引用全程可寻址
- 免训练：通过原生工具调用使用骨干既有权重
- 模型注册表支持自定义骨干，提供 7 个论文骨干的预设配置

## 适用场景

- 复现论文中 22 个多模态基准的评测结果
- 为自己的 MLLM 搭配视觉工具与编码能力做问答
- 研究工具型 Agent 的轨迹与证据记录

## 场景标签

`Agent 框架` `模型评测` `科研工具` `多模态` · 领域:Agent 开发

## 证据(README 行号)

> L19:  Teach any MLLM to think and code in visual space with precise multimodal evidence
> L59: The model chooses tools, inspects their evidence, and continues until it can answer.
> L50: - **Training-free.** Works with the backbone's existing weights through native

## 星数曲线

```mermaid
xychart-beta
    title "uclanlp/OpenVLHarness 星数(近 19 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 536 --> 769
    line [555, 557, 563, 573, 628, 655, 685, 711, 727, 739, 740, 741, 745, 748, 750, 721, 723, 725, 709]
```

2026-11-21 555 → 2026-12-20 709（+154）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b8f19790c093` · [字段定义](../../DATASET.md)*
