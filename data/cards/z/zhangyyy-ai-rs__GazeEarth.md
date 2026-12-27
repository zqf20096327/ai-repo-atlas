# zhangyyy-ai-rs/GazeEarth

⭐ 10 · Python · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/zhangyyy-ai-rs/GazeEarth) · [官网](https://zhangyyy-ai-rs.github.io/GazeEarth/) · 组织维护 · 中文 README

**训练-free 的超高分辨率遥感影像理解框架，服务科研评测**

GazeEarth 是一个免训练的遥感影像理解框架：冻结的多模态大模型先从索引总览中按问题选择证据区域，再经确定性拓扑保持的形变将原图重采样到固定画布，在局部细节与全场景上下文之间取得平衡；至多两次模型调用，无需微调、外部选择器或迭代搜索。面向遥感影像理解研究者，配套 LRS-GRO、XLRS-Bench、MME-RealWorld-RS 三个基准的评测脚本，输出预测、轨迹与结果 JSON 文件。Python 3.11 与 CUDA GPU 环境，提供 conda 环境搭建流程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 免训练：无微调、无外部选择器，至多两次模型调用
- 问题引导的区域选择 + 全场景注视形变重采样机制
- 支持 Qwen3-VL、LLaVA-v1.6、Intern-S1-mini 与 GPT-4o（经 OpenRouter）多种骨干
- 配套三个遥感基准的评测脚本与结构化输出

## 适用场景

- 在 LRS-GRO、XLRS-Bench 等基准上评测多模态大模型的遥感理解能力
- 对超高分辨率遥感影像做问题引导的细节与上下文联合解读
- 作为免训练基线与其他遥感理解方法对比

## 场景标签

`模型评测` `科研工具` · 领域:评测与运维

## 证据(README 行号)

> L18: Multimodal large language models must balance local detail against scene context when interpreting ultra-high-resol
> L24:  Python 3.11 and a CUDA GPU are recommended. Run the following commands from the repository root:
> L50: |Backbone|Model configuration|

## 星数曲线

```mermaid
xychart-beta
    title "zhangyyy-ai-rs/GazeEarth 星数(近 6 点)"
    x-axis ["2026-10-18", "2026-10-29", "2026-11-06", "2026-11-08", "2026-12-26", "2026-12-27"]
    y-axis "stars" 5 --> 11
    line [7, 6, 7, 6, 10, 10]
```

2026-10-18 7 → 2026-12-27 10（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `69a81f2ff23f` · [字段定义](../../DATASET.md)*
