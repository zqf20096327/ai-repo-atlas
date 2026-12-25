# AIAnytime/ablate

⭐ 21 · HTML · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/AIAnytime/ablate) · [官网](https://aianytime.github.io/ablate/) · 个人维护

**面向开源 LLM 的方向消融（abliteration）工具包与本地聊天应用**

ablate 定位transformer残差流中介导拒绝行为的线性方向，并通过forward hooks（运行时）或权重正交化（永久烘焙）将其移除。内置 KL 散度引导的 Optuna 搜索自动调节方向、强度与层范围，以在移除拒绝与保持能力间权衡；提供 Keyword/LLM/HF 分类器三种可插拔裁判与 HarmBench 评测管线，并支持一键推送到 Hugging Face Hub。附带的 Ablate Chat 为本地聊天应用（SQLite 存储、无遥测），ablate code 为实验性终端编码 agent。面向机制可解释性与安全研究，适用小模型（≤1.5B 可在笔记本或免费 Colab T4 上运行）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 残差流方向抽取（diff-of-means）与运行时 hook / 权重正交化两种消融方式
- Optuna + KL 散度引导的自动搜索，平衡拒绝移除与能力损伤
- 多方向（子空间）消融：band 正交化或 PCA 提取拒绝子空间
- 可插拔裁判（Keyword/LLM/HF 分类器）与基线对照评测

## 适用场景

- 研究安全行为在开源小模型中的表示方式与鲁棒性
- 本地离线运行消融后的模型进行对话
- 用 HarmBench 与 LLM 裁判量化消融前后的攻击成功率变化
- 通过 OpenAI 兼容 API 在 localhost 调用本地模型

## 场景标签

`模型评测` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L30: `ablate` finds the linear direction in a transformer's residual stream that
> L51: ## 💬 Ablate Chat: unrestricted LLMs on your own computer
> L37: It is designed for **mechanistic-interpretability and safety research** on small

## 星数曲线

```mermaid
xychart-beta
    title "AIAnytime/ablate 星数(近 12 点)"
    x-axis ["2026-11-26", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-21", "2026-12-24", "2026-12-25"]
    y-axis "stars" 9 --> 22
    line [10, 11, 12, 13, 14, 16, 17, 18, 19, 20, 21, 21]
```

2026-11-26 10 → 2026-12-25 21（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `0f75b0004057` · [字段定义](../../DATASET.md)*
