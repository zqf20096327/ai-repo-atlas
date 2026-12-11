# wangxb96/Awesome-EdgeAI

⭐ 124 · Python · NOASSERTION · 推送 2026-11-28 · [GitHub](https://github.com/wangxb96/Awesome-EdgeAI) · 组织维护

**边缘 AI 部署的论文与资源精选清单（配套综述）**

配套两篇 arXiv 综述（2501.03265 v1/v2）的资源与文献地图仓库：围绕数据-模型-系统优化与认知边缘计算，整理紧凑语言/多模态模型、工具调用 agent 的模型工件清单、端侧推理运行时表（llama.cpp、MLC LLM、ExecuTorch 等）、MCU 推理框架，以及量化、投机解码、KV 缓存、调度与硬件映射等方向的论文条目，并给出部署决策框架（定义验收、测瓶颈、选控制、验证全流程）。面向研究与工程人员在端侧部署大模型时查阅文献与选型参考。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 配套 arXiv 综述（v1 数据-模型-系统 / v2 认知边缘与 agent）的复现工件库
- 按角色组织的端侧模型工件表（Qwen3、Llama 3.2、BitNet、TinyAgent 等）
- 覆盖 CPU/GPU/移动/浏览器/MCU 的推理运行时清单与选型核对项
- 量化、投机解码、KV 缓存与调度方向的论文集合

## 适用场景

- 为边缘/端侧部署大模型寻找相关论文与基线
- 选型端侧推理运行时并对照核对项评估
- 了解认知边缘计算与端侧 agent 的文献版图

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L17: The current public preprint is Cognitive Edge Computing: A Comprehensive Survey on Optimizing Large Models and AI A
> L22: |**v2 · 7 November 2025**|**Xubin Wang, Qing Li and Weijia Jia.** Cognitive Edge Computing: A Comprehensive Survey 
> L41: ### Role-matched model artifacts

## 星数曲线

```mermaid
xychart-beta
    title "wangxb96/Awesome-EdgeAI 星数(近 6 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-16", "2026-12-03", "2026-12-10", "2026-12-11"]
    y-axis "stars" 118 --> 125
    line [119, 120, 122, 123, 124, 124]
```

2026-11-12 119 → 2026-12-11 124（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `e7d94ef48239` · [字段定义](../../DATASET.md)*
