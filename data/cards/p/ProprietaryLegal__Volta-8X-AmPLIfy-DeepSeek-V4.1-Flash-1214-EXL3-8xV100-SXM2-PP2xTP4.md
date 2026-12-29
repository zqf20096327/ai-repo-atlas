# ProprietaryLegal/Volta-8X-AmPLIfy-DeepSeek-V4.1-Flash-1214-EXL3-8xV100-SXM2-PP2xTP4

⭐ 46 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/ProprietaryLegal/Volta-8X-AmPLIfy-DeepSeek-V4.1-Flash-1214-EXL3-8xV100-SXM2-PP2xTP4) · [官网](https://huggingface.co/ProprietaryLegal/Volta-8X-AmPLIfy-DeepSeek-V4.1-Flash-1214-EXL3-8xV100-SXM2-PP2xTP4) · 个人维护

**在 8 张 V100 上本地运行 DeepSeek-V4.1-Flash 量化版**

一套脚本与量化模型组合：将 DeepSeek-V4.1-Flash-1214 以自制的 4-bit 与 EXL3 混合量化放入八张 V100-SXM2 32GB 显卡（PP2×TP4），通过 vLLM 的 SM70 分支引擎与 OpenAI 兼容 API 提供服务，支持 524K 上下文与四路并发对话，附投机解码、读入/写出速度与量化保真度对比数据。面向拥有 V100 集群硬件的用户，一条安装脚本完成校验、编译、拉取模型与冒烟测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 混合量化：7,449 专家保持原 4-bit，7,911 个以 EXL3 平均 2.4 bit 存储
- 为 Volta sm_70 编写内核，量化输出与全模型同 token 率均值 95.2%
- 四个 524,288 token 对话槽位，内存借用机制
- 提供 speed/quality 测量表格与复现条件说明

## 适用场景

- 在没有 Hopper/Ampere 新卡的 V100 服务器上本地部署 DeepSeek 长上下文模型
- 法律文本处理场景下运行本地量化推理服务
- 复现或研究 EXL3 混合量化与流水线/张量并行部署方案

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L5: DeepSeek-V4.1-Flash-1214 on eight Tesla V100 cards: two pipeline stages of four tensor-parallel cards, all 15,360 ro
> L7: OpenAI-compatible API. It writes at about 240 tokens a second and reads a 128,000-token prompt in about 11 seconds.
> L13: The engine is PLI Labs' copy of 1Cat-vLLM, the SM70 fork of vLLM; its whole source

## 星数曲线

```mermaid
xychart-beta
    title "ProprietaryLegal/Volta-8X-AmPLIfy-DeepSeek-V4.1-Flash-1214-EXL3-8xV100-SXM2-PP2xTP4 星数(近 3 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 42 --> 47
    line [43, 46, 46]
```

2026-12-27 43 → 2026-12-29 46（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `3aeedcb214f6` · [字段定义](../../DATASET.md)*
