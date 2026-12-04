# uclanlp/OpenVLHarness

⭐ 740 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/uclanlp/OpenVLHarness) · [官网](https://openvlharness.github.io/) · 组织维护

**让多模态模型以工具调用方式回答视觉问题的 agent 框架**

论文 OpenVLHarness 的官方代码实现：围绕多模态大模型构建 agent harness，提供九项任务级能力（视觉定位、OCR、深度估计、缩放检查、文本/图像搜索、网页访问、Python 编码 agent），配合多模态记忆机制让图像、掩码、深度图等中间证据在整个问题过程中保持可寻址。通过工具路由服务接入 SAM 3、PaddleOCR-VL、Depth Anything 3 等感知服务与 Serper 搜索 API，支持在 seven 个 backbone 间切换 preset，无需微调，附带 22 个基准的评测层（openvlharness-eval 命令）。部署需自建 GPU 模型服务并配置 Serper 付费 API 密钥。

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

- 九项能力接口 + 多模态记忆（图像/框/掩码/深度图全程可寻址）
- 训练-free：经原生 tool calling 使用 backbone 现有权重，支持在模型注册表中添加自定义模型
- 工具路由服务统一管理 GPU 感知服务，并上报降级/失败诊断（/backend-status）
- 内置评测层：基准加载器、judge 与 runner，支持可复现采样评测

## 适用场景

- 为视觉问答任务搭建带工具调用与证据链的多模态 agent
- 在自选 backbone 上复现论文的多基准评测结果
- 构建需要定位、深度估计与网络检索组合的视觉推理流水线

## 场景标签

`Agent 框架` `多模态` `模型评测` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L19:  Teach any MLLM to think and code in visual space with precise multimodal evidence
> L56: The model chooses tools, inspects their evidence, and continues until it can answer.
> L63: - **Python Coding Agent:** the backbone writes code in a separate context to

## 星数曲线

```mermaid
xychart-beta
    title "uclanlp/OpenVLHarness 星数(近 23 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 394 --> 771
    line [425, 448, 455, 473, 483, 498, 512, 524, 536, 549, 552, 555, 557, 563, 573, 628, 655, 685, 711, 727, 739, 740, 740]
```

2026-11-08 425 → 2026-12-04 740（+315）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `2b0772bb25db` · [字段定义](../../DATASET.md)*
