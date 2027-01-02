# xingbpshen/prompt4trust

⭐ 14 · Python · MIT · 推送 2026-11-02 · [GitHub](https://github.com/xingbpshen/prompt4trust) · 组织维护

**面向医学影像 MLLM 置信度校准的强化学习提示增强框架（论文官方实现）**

ICCV 2025 workshop 论文 Prompt4Trust 的官方实现：训练一个轻量 LLM 作为策略模型，生成上下文感知的辅助提示，引导下游多模态大模型输出与真实准确度更一致的置信度分数。基于 TRL 的 GRPO 训练，配合 vLLM 双服务器采样动作与计算奖励；训练需至少 4 张 NVIDIA GPU，也提供已训练的 CGP Generator 供跳过训练。数据集为 PMC-VQA，面向医学影像/临床 AI 研究者复现实验。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 强化学习（GRPO/TRL）训练策略 LLM 生成辅助提示以校准置信度
- vLLM 双服务器架构：一个采样动作、一个运行下游模型计算奖励
- 支持从 Hugging Face 下载开源 LLM/MLLM 或本地路径加载模型
- 提供已训练的 CGP Generator 可跳过训练直接评估

## 适用场景

- 在 PMC-VQA 基准上复现论文的置信度校准实验
- 为医疗场景的多模态大模型输出训练校准提示生成器
- 研究提示增强对 MLLM 可靠性与任务性能的影响

## 场景标签

`提示工程` `强化学习` `多模态` · 领域:Agent 开发

## 证据(README 行号)

> L17: Multimodal large language models (MLLMs) show great potential for healthcare applications, but their clinical deplo
> L74: By default, the policy model will be trained with GRPO using TRL support. Run the following command to start traini

## 星数曲线

```mermaid
xychart-beta
    title "xingbpshen/prompt4trust 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-03 14 → 2027-01-02 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `a0f4517a6e0a` · [字段定义](../../DATASET.md)*
