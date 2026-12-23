# tsinghua-fib-lab/SmartAgent

⭐ 29 · Python · MIT · 推送 2026-11-05 · [GitHub](https://github.com/tsinghua-fib-lab/SmartAgent) · 组织维护 · 中文 README

**论文配套代码：三阶段思维链训练具身个性化 agent**

AAAI 2026 论文 SmartAgent 的官方仓库，提出 Chain-of-User-Thought（COUT）推理范式，分三个思维阶段完成具身个性化 agent 训练：GUI 操作搜索候选池、推理指令背后的潜在需求、在候选池内向用户推荐物品。附 SmartSpot 基准数据集（Google Drive 提供图像与中英文标注数据），支持数据预处理、LoRA 训练、评估与权重转换流程，面向研究与复现者。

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

- 三阶段 COUT 推理范式（GUI 搜索→需求推理→推荐）
- SmartSpot 基准：图像数据与中英文标注数据下载
- 提供训练、评估、LoRA checkpoint 转换的完整脚本

## 适用场景

- 复现论文中的具身个性化 agent 实验
- 研究用户隐含需求推理与个性化推荐结合的 agent 方法
- 使用 SmartSpot 基准评测多模态 LLM agent

## 场景标签

`多模态` `微调` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L11: We formulate COUT to achieve embodied personalized agent training in terms of three stages of thought. In Thought #
> L21: Install the Python dependencies:

## 星数曲线

```mermaid
xychart-beta
    title "tsinghua-fib-lab/SmartAgent 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 28 --> 30
    line [29, 29]
```

2026-11-24 29 → 2026-12-23 29（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `5b9ce5749e75` · [字段定义](../../DATASET.md)*
