# EigenformAI/modulo

⭐ 42 · Python · 推送 2026-11-28 · [GitHub](https://github.com/EigenformAI/modulo) · [官网](https://www.eigenform.ai/ ) · 组织维护

**让本地模型用工具自行调整自身激活态的库**

Modulo 是一个 Python 库，向运行本地开源权重模型的 agent 暴露 steer(concept, strength) 等工具，在生成时向残差流注入 steering 向量；向量逐回合衰减（0.85×）、可被 drop 撤销，模型还可用 create 以对比系统提示词生成新向量，用 report 记录效果。既可嵌入既有 agent harness（SteeringAgent），也可通过 setup.sh/run.sh 独立运行演示；README 明示模型自我评估转向效果的能力有限，并配有对照实验与回放评分流程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- steer/drop/report/create 四个工具：注入、撤销、汇报与自建 steering 向量
- 向量逐回合 0.85× 衰减、最多 4 个活跃、强度钳制、去退化与 kill switch 等安全机制
- 向量来源：社区索引、HuggingFace 仓库拉取，缺失 starter 向量自动提取
- 内置控制实验模式（真实/伪/随机方向）与盲评回放脚本

## 适用场景

- 让本地模型在工作时自行尝试并评估不同 disposition 的转向效果
- 面向 7B/3B 本地模型做 mechanistic interpretability 与 steering 向量研究
- 为 agent harness 接入 activation steering 能力

## 场景标签

`Agent 框架` `科研工具` · 领域:Agent 开发

## 证据(README 行号)

> L5: A library for letting local language models steer their own activations.
> L40: ### As a library (for existing agent harnesses)
> L132: GPU with 24GB+ VRAM (7B models) or 8GB+ (3B models). Python 3.10+, CUDA 12.x. See AGENTS.md for full details.

## 星数曲线

```mermaid
xychart-beta
    title "EigenformAI/modulo 星数(近 8 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-08", "2026-11-21", "2026-12-02"]
    y-axis "stars" 1 --> 45
    line [4, 18, 22, 28, 31, 41, 42, 42]
```

2026-10-28 4 → 2026-12-02 42（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `69f23f30a5c2` · [字段定义](../../DATASET.md)*
