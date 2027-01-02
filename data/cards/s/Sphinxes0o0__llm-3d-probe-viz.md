# Sphinxes0o0/llm-3d-probe-viz

⭐ 3 · JavaScript · 推送 2026-12-15 · [GitHub](https://github.com/Sphinxes0o0/llm-3d-probe-viz) · 个人维护 · 中文 README

**浏览器中的 LLM 激活与探针 3D 可视化工具**

前端 Node.js + WebGL 2、后端 Python（HF Transformers 与 llama-cpp-python 双引擎）的应用：逐词生成时以 3D 形式展示各层激活、下一词概率、分类探针读数与稀疏归因。支持 13 步离线回放与 WS 实时推理两种模式，提供 Layer×Token、探针曲线、Logit Lens、双 Prompt 对比等实验室视图，可加载自训练的 torch Linear 探针（.pt/.safetensors）。仓库不含模型权重，默认探针为固定种子随机权重、未经训练。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 3D 展示逐 token 的全层激活与残差流，支持展开单层与全部层切片
- 离线 13 步回放与 WS 实时推理双模式，连接失败自动回退回放
- 支持加载自定义 torch Linear 探针及 Qwen3.5-2B + SingProbe 配置
- 实验室视图提供 Logit Lens、双 Prompt 对比与探针曲线分析

## 适用场景

- 直观查看语言模型生成时各层激活的变化过程
- 加载自己训练的分类探针观察其读数
- 对比两个提示词在同一模型下的生成差异
- 无 GPU 环境下用离线录制回放演示模型内部状态

## 场景标签

 · 领域:模型可解释性/可视化

## 证据(README 行号)

> L1: # ProbeScope · LLM 推理与线性探针
> L3: 在浏览器里跟踪语言模型逐词生成的过程。点击一个 Token，查看当时各层的激活、下一词概率和分类头读数。内置 13 步离线回放，实时模式支持输入自己的提示词。

## 星数曲线

```mermaid
xychart-beta
    title "Sphinxes0o0/llm-3d-probe-viz 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `eed9bd535c4a` · [字段定义](../../DATASET.md)*
