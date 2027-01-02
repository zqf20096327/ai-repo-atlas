# ProprietaryLegal/V100-MegaSpeed-Honeypot-V-4-DeepSeek-V4.1-Flash-1214-NVFP4-RAM-4x32GB-TP4

⭐ 6 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-4-DeepSeek-V4.1-Flash-1214-NVFP4-RAM-4x32GB-TP4) · [官网](https://huggingface.co/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-4-DeepSeek-V4.1-Flash-1214-NVFP4-RAM-4x32GB-TP4) · 个人维护

**在 4 卡 Tesla V100 上本地推理 DeepSeek-V4.1 的部署工程**

将 DeepSeek-V4.1-Flash-1214（15360 个路由专家，DeepSeek 发布的 4 位权重）部署在一块四卡 V100-SXM2 32GB NVLink 主板上：专家全部驻留主机内存，约五分之二随对话动态驻留显卡，未驻留部分由 CPU 从内存计算。引擎为 vLLM 的 SM70 fork（1Cat-vLLM），提供 OpenAI 与 Anthropic 兼容 API、模型自带 drafter 投机解码。脚本从源码构建引擎并下载转换后的权重（421GB）。README 声明仅在作者自有两台 Ubuntu 24.04 机器上完成测试，未在其他机器/驱动组合上验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 专家全量驻留 RAM、热专家动态上调显卡的 CPU-GPU 混合推理方案
- 基于 vLLM fork，提供 OpenAI/Anthropic 兼容 API
- 模型自带 drafter 的投机解码，一轮最多 6 行
- README 附基准表与相对 CPU 精确运行的 KL 偏差测量

## 适用场景

- 在现有 V100 NVLink 主板上本地部署大参数 MoE 模型
- 本地服务 128K 以上长上下文对话
- 需要 OpenAI 兼容 API 的自托管推理服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L12: model's own drafter (DSpark), vLLM's OpenAI and Anthropic APIs. The engine is PLI Labs' copy of 1Cat-vLLM, the SM70
> L15: On our four cards, at 200 W each, one chat writes 114 to 133 tokens a second, depending on the text, a prompt of 12
> L28: You need four V100-SXM2 32 GB on one NVLink board, 308 GiB of memory (411 is better), eight processor cores with AV

## 星数曲线

```mermaid
xychart-beta
    title "ProprietaryLegal/V100-MegaSpeed-Honeypot-V-4-DeepSeek-V4.1-Flash-1214-NVFP4-RAM-4x32GB-TP4 星数(近 3 点)"
    x-axis ["2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 7
    line [4, 6, 6]
```

2026-12-30 4 → 2027-01-02 6（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `d6018900f5a8` · [字段定义](../../DATASET.md)*
