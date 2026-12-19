# AEON-7/Gemma-4-26B-A4B-it-Uncensored-NVFP4

⭐ 46 · 推送 2026-12-14 · [GitHub](https://github.com/AEON-7/Gemma-4-26B-A4B-it-Uncensored-NVFP4) · [官网](https://huggingface.co/AEON-7/Gemma-4-26B-A4B-it-Uncensored-NVFP4) · 组织维护

**为 DGX Spark 优化的 NVFP4 量化 Gemma-4 MoE 模型权重与推理配方**

基于 TrevorJS/gemma-4-26B-A4B-it-uncensored 的 NVFP4 量化权重（26B 总参数 / 约 4B 激活，128 专家取 top-8，262k 上下文，磁盘 15.3 GB）。README 提供在 DGX Spark/GB10 上通过 AEON vLLM Ultimate 容器配合 DFlash 投机解码（n=10）运行的完整配方，包含按镜像标签划分的 drafter 后端约束、vLLM 侧三项缺陷的修复说明，以及按类别和上下文长度分层的吞吐基准表。权重以 Apache-2.0 发布于 Hugging Face。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- NVFP4 量化 Gemma-4 MoE 权重，15.3 GB 磁盘 / 16.25 GB 显存加载
- DFlash 投机解码（n=10）+ 专用 vLLM 容器的 DGX Spark 运行配方
- 262,144 token 上下文、视觉塔（27 层 ViT BF16）与原生工具调用
- 记录 vLLM PR #40898/#41703 修复前后的验收率与吞吐对比数据

## 适用场景

- 在 DGX Spark/GB10 上本地运行 26B 级 MoE 聊天/Agent 模型
- 长上下文代码生成、推理与 JSON 抽取类推理服务
- 需要 OpenAI 兼容接口的多模态本地部署

## 场景标签

`模型量化` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: pipeline_tag: text-generation
> L84: ## Quick Start
> L141: |Architecture|Gemma 4 Mixture of Experts|

## 星数曲线

```mermaid
xychart-beta
    title "AEON-7/Gemma-4-26B-A4B-it-Uncensored-NVFP4 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-19"]
    y-axis "stars" 45 --> 47
    line [46, 46]
```

2026-12-16 46 → 2026-12-19 46（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `991a3e85fbfc` · [字段定义](../../DATASET.md)*
