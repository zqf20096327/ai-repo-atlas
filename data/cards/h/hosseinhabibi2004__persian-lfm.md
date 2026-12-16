# hosseinhabibi2004/persian-lfm

⭐ 4 · Jupyter Notebook · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/hosseinhabibi2004/persian-lfm) · [官网](https://huggingface.co/hosseinhabibi2004/LFM3-1.7B-fa) · 个人维护

**将 LFM3-1.7B 适配到波斯语的训练笔记本与评测复现集**

面向 LiquidAI LFM3-1.7B 的波斯语适配工程记录库：提供按序执行的 Jupyter 笔记本链——tokenizer 扩展（新增 3,000 波斯词元）、40M token 继续预训练、LoRA SFT、GRPO 工具调用与指令约束训练，每阶段合并后做统一评测并保留真实运行日志。配套发布适配模型、波斯语手机助手工具数据集与评测结果文件；复现需 16–40GB GPU，依赖经 uv/pyproject 锁定。作者声明为小规模实验而非生产模型，其中一个 GRPO 笔记本因上游无许可证未收录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 五阶段训练链：tokenizer 扩展→CPT→SFT→GRPO 工具调用→GRPO 指令约束
- 笔记本为已执行版本，单元输出即真实运行日志
- 每阶段统一评测套件，结果存于 eval_results.json 与 CSV
- 各笔记本内置 SMOKE_TEST 模式，支持小规模试跑

## 适用场景

- 复现波斯语 LLM 的继续预训练与对齐全流程
- 研究 tokenizer 扩展在低资源语言上的效果
- 复用其工具调用与指令遵循评测集做对比实验

## 场景标签

`模型训练` `微调` `强化学习` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: Notebooks, run outputs and evaluation results for `hosseinhabibi2004/LFM3-1.7B-fa`.
> L6: Chain: extended tokenizer (+3,000 Persian tokens) -> continued pre-training (40M tokens) -> SFT (LoRA) -> GRPO for t
> L45: What moved: Persian text modeling (bits per byte), instruction following (0.55 to 0.82) and tool calling on the pho

## 星数曲线

```mermaid
xychart-beta
    title "hosseinhabibi2004/persian-lfm 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-14", "2026-12-16"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-10 3 → 2026-12-16 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `feb1181b3bb1` · [字段定义](../../DATASET.md)*
