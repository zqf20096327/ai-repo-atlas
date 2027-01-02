# AIAnytime/ablate

⭐ 28 · HTML · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/AIAnytime/ablate) · [官网](https://aianytime.github.io/ablate/) · 个人维护

**对开源 LLM 做拒绝方向消融的工具包与本地聊天应用**

ablate 通过在残差流中定位并移除拒绝方向的线性表示，实现模型消融：支持运行时 forward hooks 与权重正交化（bake）两种方式，附带 KL 散度引导的 Optuna 超参搜索和关键词/LLM 评判评估。面向机械可解释性与安全研究者，针对可在笔记本或免费 Colab T4 上运行的小型开源模型。同时提供本地聊天界面（含 OpenAI 兼容 API）和实验性终端编码 agent。Apache-2.0 许可，附研究论文 DOI。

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

- 残差流拒绝方向提取（diff-of-means）与运行时/烘焙两种消融方式
- KL 引导的 Optuna 搜索自动调节方向、强度与层带
- 多方向（子空间）消融支持 band 与 pca 方法
- HarmBench + 可插拔评判器（关键词/LLM judge）评估

## 适用场景

- 研究安全行为在 transformer 中的表示方式
- 为小型开源模型生成消融后的检查点
- 在本地离线运行消融后的模型进行对话
- 对消融效果做拒绝率与 KL 漂移量化评估

## 场景标签

`模型评测` `推理引擎` · 领域:评测与运维

## 证据(README 行号)

> L32: `ablate` finds the linear direction in a transformer's residual stream that
> L39: It is designed for **mechanistic-interpretability and safety research** on small
> L58: ## 💬 Ablate Chat: unrestricted LLMs on your own computer

## 星数曲线

```mermaid
xychart-beta
    title "AIAnytime/ablate 星数(近 15 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-21", "2026-12-24", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 11 --> 29
    line [12, 13, 14, 16, 17, 18, 19, 20, 21, 22, 23, 24, 26, 28, 28]
```

2026-12-04 12 → 2027-01-02 28（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `dcd2c5da0d62` · [字段定义](../../DATASET.md)*
