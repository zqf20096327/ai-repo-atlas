# d3xvn/loupe

⭐ 3 · TypeScript · MIT · 推送 2026-12-13 · [GitHub](https://github.com/d3xvn/loupe) · [官网](https://d3xvn.com/loupe) · 个人维护

**在浏览器里以等距地图探索并运行 HuggingFace 语言模型**

一个纯浏览器端的 Transformer 模型可视化工具：输入 Hugging Face 模型 ID 或本地 safetensors 文件即可生成模型结构的等距地图，仅读取 config 与文件头部索引，30B 模型也可秒级打开。内置约 1,500 行 TypeScript/WGSL 的 WebGPU 推理引擎，可运行约 2.5 GB 以内的 Llama 系与 GPT-2 模型（128 token 内），展示每层 logit lens、注意力模式与激活神经元，并支持关闭任意注意力头/MLP 对比输出变化，实验可经 URL 分享。量化权重与 MoE/编码-解码模型的运行不支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- WebGPU 手写内核引擎，无 ML 库依赖，权重以 bfloat16/float16 原格式上传
- logit lens、注意力头观察、神经元激活与组件开关对比
- 仅读 safetensors 头部索引即可打开超大模型
- 与 Hugging Face transformers float32 数值对照验证

## 适用场景

- 逐层观察模型对下一 token 的预测（logit lens）
- 关闭特定注意力头或 MLP 观察输出变化
- 以地图形式探索 MoE、视觉-语言等模型的组件结构

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: Open any language model on Hugging Face as an isometric map of its parts, run small ones on your own GPU, and switch
> L12: - **Runs small models on your GPU.** Pressing Run downloads the weights straight from Hugging Face and runs the mod

## 星数曲线

```mermaid
xychart-beta
    title "d3xvn/loupe 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-18"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-17 3 → 2026-12-18 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `d00618fd7983` · [字段定义](../../DATASET.md)*
