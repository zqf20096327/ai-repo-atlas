# NandhaKishorM/sthiti

⭐ 184 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/NandhaKishorM/sthiti) · [官网](https://sthiti.embedding.in) · 个人维护

**持续学习知识注入库：逐条给语言模型添加事实且不遗忘**

Python 包，向已发布的 transformers 语言模型逐条注入新事实：每个主题在前层添加两个神经元（检测器+值向量），不改动原有权重；支持带答案的问题或无答案的纯文本（模型自生成学习问题并自检）。README 报告 Qwen 模型上学 1,000 条事实后旧事实与 MMLU/WikiText 指标的保持情况，并与 LoRA 等方法在持续编辑场景下做了实验记录。维护者声明单模型自检、无第二模型参与，且笔记本 CPU 上每条事实需数分钟。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每主题添加 2 个神经元（约 12-30 KB），不训练原有权重
- 支持无答案键学习：模型自写学习问题并自检保留
- 输出仍是普通 transformers 模型，无需第二模型
- 提供 studies/ 目录下实验代码与结果文件

## 适用场景

- 模型发布后持续向其注入新事实而不重训
- 研究知识编辑方法的遗忘与保持度量
- 在自己的模型上复现 one-at-a-time 持续学习实验

## 场景标签

 · 领域:AI 安全/持续学习与知识编辑

## 证据(README 行号)

> L38: **In short.** Sthiti teaches a language model new facts after release, one at a time, for as long as it is used,
> L100: The package, one `sthiti.learn` call per fact on a plain transformers model, reproduces the study's one-at-a-time

## 星数曲线

```mermaid
xychart-beta
    title "NandhaKishorM/sthiti 星数(近 18 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 34 --> 197
    line [47, 112, 130, 150, 160, 165, 170, 171, 172, 175, 177, 179, 180, 181, 182, 183, 184, 184]
```

2026-12-03 47 → 2026-12-26 184（+137）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `52c6496f5d9b` · [字段定义](../../DATASET.md)*
