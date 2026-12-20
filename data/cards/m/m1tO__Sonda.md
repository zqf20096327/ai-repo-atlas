# m1tO/Sonda

⭐ 5 · C · MIT · 推送 2026-12-15 · [GitHub](https://github.com/m1tO/Sonda) · [官网](https://mithole.com/blog/sonda-un-giocattolo-per-curiosare-dentro-un-llm) · 个人维护

**在本地探索 Qwen3 模型内部 SAE 特征的 Windows 工具**

面向 Windows x64 的本地应用，用于查看 Qwen3/Qwen3.5 模型的稀疏自编码器（SAE）特征：逐 token 显示激活的特征、比较两组句子的特征差异、通过增减特征方向对生成进行引导，并在内置语料或自有文本中检索特征的最强样例。本地小模型可为特征提议命名，Qwen3.5 部分特征名来自 Neuronpedia。基于 C 与 llama.cpp 编写，使用 Qwen-Scope SAE，全部在本地 CPU 或 NVIDIA GPU 上运行；提供 Windows 安装包与 Linux 终端版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 逐 token 查看 SAE 特征激活，并支持两组句子对比
- 通过添加/关闭特征方向对模型生成进行引导
- 本地 Qwen3-4B-Instruct 依据样例为特征提议名称
- 提供 Windows 安装包及 btop 风格的 Linux 终端界面

## 适用场景

- 检查某句话在 Qwen3 各层触发了哪些 SAE 特征
- 通过开关特征观察模型输出行为的变化
- 在自己的文本文件上检索某特征的强激活样例

## 场景标签

 · 领域:AI 可解释性/机制可解释性工具

## 证据(README 行号)

> L7: **Sonda** is a Windows x64 app for looking inside Qwen3 and Qwen3.5 language models. Type a sentence and see which
> L12: Neuronpedia are downloaded and shown, marked [NP]. It is written in C on top of llama.cpp and
> L13: uses the Qwen-Scope SAEs. Everything runs locally, on the CPU or on a

## 星数曲线

```mermaid
xychart-beta
    title "m1tO/Sonda 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-20"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-17 5 → 2026-12-20 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `5b7e8c4b22a2` · [字段定义](../../DATASET.md)*
