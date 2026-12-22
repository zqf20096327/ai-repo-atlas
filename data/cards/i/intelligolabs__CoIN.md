# intelligolabs/CoIN

⭐ 33 · Python · NOASSERTION · 推送 2026-12-12 · [GitHub](https://github.com/intelligolabs/CoIN) · [官网](https://intelligolabs.github.io/CoIN/) · 组织维护

**面向具身导航研究者的人机协作目标导航方法与基准**

ICCV 2025 论文 CoIN 的官方代码库，提出在导航过程中通过开放式对话主动向人类提问以消除目标实例歧义的方法 AIUTA：用 VLM 做目标检测与观测描述，自提问模型生成自对话，不确定性估计缓解感知误差，交互触发模块决定是否询问用户。配套发布 CoIN-Bench（支持真实与模拟人类评估）及可选的 IDKVQA 数据集。代码基于 VLFM 构建，需设置 OpenAI/Groq 等密钥运行 LLM 客户端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AIUTA 方法：不确定性感知的人机交互触发机制
- CoIN-Bench 基准，支持真实与模拟人类两种评估
- 提供多模态不确定性估计的 notebook 示例
- 附带 IDKVQA 数据集的基线复现脚本

## 适用场景

- 复现论文中的实例目标导航实验
- 评估不确定条件下的人机对话导航策略
- 在 IDKVQA 数据集上运行与评测 LLaVA 基线

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L1: Collaborative Instance Object Navigation: Leveraging Uncertainty-Awareness to Minimize Human-Agent Dialogues [ICCV 2
> L14: ## Abstract
> L26: ## Download CoIN-Bench

## 星数曲线

```mermaid
xychart-beta
    title "intelligolabs/CoIN 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 32 --> 34
    line [33, 33]
```

2026-11-23 33 → 2026-12-22 33（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `2be1ba78b008` · [字段定义](../../DATASET.md)*
