# uclanlp/OpenVLHarness

⭐ 747 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/uclanlp/OpenVLHarness) · [官网](https://openvlharness.github.io/) · 组织维护

**给多模态大模型加装视觉工具调用与多模态记忆的研究框架**

ICLR 2027 论文的开源实现：通过九个任务级能力接口（视觉定位、OCR、深度估计、缩放、网页/图像搜索等）让骨干模型在视觉空间中选择工具、检查证据并迭代作答；图像、框、掩码、深度图与网页引用在同一问题内保持可寻址，Python 编码代理在独立上下文中对存储结果做计算。免训练，依赖原生工具调用。安装需 Python 3.10+，本地需部署 Qwen3-VL 及感知工具服务，搜索依赖 Serper 付费 API；编码工具在宿主机以用户权限执行生成代码，无沙箱。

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

- 九项能力接口 + 多模态记忆（图像/框/掩码/深度图可寻址）
- 免训练：经原生工具调用使用骨干模型现有权重
- 可更换骨干：注册表覆盖 Qwen、GPT、Kimi 等模型家族
- 工具以独立 GPU 服务形式挂在路由器之后

## 适用场景

- 复现论文中 22 个多模态基准的评估结果
- 让本地或 API 多模态模型具备定位、深度估计与视觉搜索能力
- 检查带完整轨迹记录的模型作答过程

## 场景标签

`多模态` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L20:  Teach any MLLM to think and code in visual space with precise multimodal evidence
> L62: The model chooses tools, inspects their evidence, and continues until it can answer.
> L65: - **Capability layer:** nine task-level interfaces turn tool outputs into readable

## 星数曲线

```mermaid
xychart-beta
    title "uclanlp/OpenVLHarness 星数(近 19 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 705 --> 754
    line [711, 727, 739, 740, 741, 745, 748, 750, 721, 723, 725, 709, 713, 722, 726, 732, 741, 746, 747]
```

2026-11-29 711 → 2026-12-28 747（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `852788df2d58` · [字段定义](../../DATASET.md)*
