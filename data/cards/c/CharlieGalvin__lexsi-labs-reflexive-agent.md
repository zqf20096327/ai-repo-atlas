# CharlieGalvin/lexsi-labs-reflexive-agent

⭐ 6 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/CharlieGalvin/lexsi-labs-reflexive-agent) · [官网](https://huggingface.co/reagent-lexsi/sft-aya32b-r16-v2) · 个人维护

**Agent 幻觉自愈训练环：检测失败并重训模型**

面向 Aya Expanse 32B 的检测→修正→重训→门控闭环：分类器标记 Tool/Arg/Loop 三类失败，教师模型 GLM-5.3-Flash 生成经 τ²-bench 验证的修正对话，QLoRA 适配器重训，预注册的部署门控决定是否换上新适配器。为 Lexsi Labs 黑客松 Track 3 构建，附模型、数据集、全部对话与交互演示于 Hugging Face。基准在 τ²-bench 上报告，支持全自动无人值守循环运行。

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

- classifier+teacher+QLoRA trainer+预注册门控的四段闭环
- 自动模式可在 GPU pod 上无人值守检测、修正、重训并替换适配器
- 发布全部适配器溯源、全部对话及交互式演示
- 支持 SFT 与 GRPO 两种训练路线对比

## 适用场景

- 对自托管 agent 做幻觉检测与纠正性微调
- 复现或扩展 detect→fix→retrain→gate 训练循环
- 在 τ²-bench 上评估工具调用可靠性

## 场景标签

`微调` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L117: - **A classifier** (`reflexive.hallucination`) that labels every failure **Tool**, **Arg** or **Loop**.
> L120: - **A trainer** that fits a QLoRA adapter (rank 16) on the fixes.

## 星数曲线

```mermaid
xychart-beta
    title "CharlieGalvin/lexsi-labs-reflexive-agent 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-10", "2026-12-11"]
    y-axis "stars" 2 --> 7
    line [3, 5, 6, 6]
```

2026-12-04 3 → 2026-12-11 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `5acfdbaa82ac` · [字段定义](../../DATASET.md)*
