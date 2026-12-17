# InternLM/Intern-Decision

⭐ 801 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/InternLM/Intern-Decision) · 组织维护 · 中文 README

**开源多模态结构化决策模型（0.8B–27B）及训练推理工具链**

基于 Qwen3.5/Qwen3.8 构建的多模态结构化决策模型仓库：输入共享 state、可选图像与类型化问题模式（choice/score/noul），单次前向传播输出各字段的校准概率分布，不做自由文本生成。仓库提供 HF、XTuner、LMDeploy 三套推理后端、基准打分、温度校准脚本、训练流程与浏览器 demo。需要 Linux、Python 3.12 与 CUDA；三个后端要求独立虚拟环境，校准温度按 checkpoint 逐个提供，跨后端不保证逐位一致。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单次前向输出全字段校准概率分布，无自由文本生成
- 1,203 单 token 答案码本，非因果全注意力与 Gated DeltaNet 混合架构
- HF / XTuner / LMDeploy 三种推理后端及 LMDeploy 决策服务 API
- checkpoint 级全局温度校准，降低 ECE

## 适用场景

- 自动驾驶规划、具身双臂控制等需要结构化决策输出的任务
- 科学文献重排、湿实验联锁等多模态决策场景
- 在自有 JSONL 数据上训练决策模型

## 场景标签

`多模态` `微调` · 领域:感知与多模态

## 证据(README 行号)

> L15: **Sage-Decision-1.5** (v1.5, `0.8B / 2B / 4B / 9B / 27B`) and **Intern-Decision** (v1.0, `0.8B / 2B / 4B`) are mult
> L17: Compared with v1.0, **Sage-Decision-1.5** upgrades the full-attention layers to **non-causal (bidirectional) attent

## 星数曲线

```mermaid
xychart-beta
    title "InternLM/Intern-Decision 星数(近 22 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 798 --> 838
    line [809, 810, 812, 813, 814, 815, 821, 822, 823, 824, 825, 824, 823, 824, 828, 830, 832, 833, 834, 835, 801, 801]
```

2026-11-18 809 → 2026-12-17 801（-8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `4dc073b79dcd` · [字段定义](../../DATASET.md)*
