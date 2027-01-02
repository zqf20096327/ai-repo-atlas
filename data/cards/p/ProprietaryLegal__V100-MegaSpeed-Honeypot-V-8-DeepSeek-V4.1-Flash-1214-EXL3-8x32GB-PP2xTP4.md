# ProprietaryLegal/V100-MegaSpeed-Honeypot-V-8-DeepSeek-V4.1-Flash-1214-EXL3-8x32GB-PP2xTP4

⭐ 48 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-8-DeepSeek-V4.1-Flash-1214-EXL3-8x32GB-PP2xTP4) · [官网](https://huggingface.co/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-8-DeepSeek-V4.1-Flash-1214-EXL3-8x32GB-PP2xTP4) · 个人维护

**在八张 32GB V100 上本地运行 DeepSeek V4.1 Flash 的推理部署套件**

将 DeepSeek-V4.1-Flash-1214 部署到 8 张 V100-SXM2 32GB（2 组 NVLink 板 ×4 卡，PP2×TP4）的脚本化部署工程：全部 15,360 个路由专家放入显存，采用原版 4-bit 与 EXL3 2.4bpw 混合量化，配合 DSpark 投机解码与内存借让机制。引擎基于 vLLM 的 SM70 fork（1Cat-vLLM），对外提供 OpenAI 兼容 API。脚本自动下载模型文件（352GB）、编译内核并启动冒烟测试。README 给出自测的速度、显存占用及与原版模型的逐位置输出对比数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 混合量化方案：7,449 个专家保持原版 4-bit，7,911 个用 EXL3 平均 2.4bpw 编码
- 基于 vLLM SM70 fork 的引擎与 79 个内核库，源码随仓库提供
- 提供 OpenAI 兼容 API、DSpark 投机解码与四路 524,288 token 会话槽位
- 附量化质量对比表（与原版模型逐位置 token 一致率与 KL 散度）

## 适用场景

- 在现有 V100 集群上本地部署 DeepSeek 大模型推理服务
- 需要 128K 以上长上下文处理的本地推理场景
- 参考其量化与内核方案部署到其他文本领域

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L17: The engine is PLI Labs' copy of 1Cat-vLLM, the SM70 fork of vLLM; its whole source
> L10: experts in card memory (7,449 in the model's own 4-bit format, 7,911 in EXL3 at 2.4 bits a weight on average), four
> L11: OpenAI-compatible API. It writes code at about 320 tokens a second and prose at about 180, and reads a 128,000-toke

## 星数曲线

```mermaid
xychart-beta
    title "ProprietaryLegal/V100-MegaSpeed-Honeypot-V-8-DeepSeek-V4.1-Flash-1214-EXL3-8x32GB-PP2xTP4 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 47 --> 49
    line [48, 48]
```

2026-12-31 48 → 2027-01-02 48（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `cc78f49a32ce` · [字段定义](../../DATASET.md)*
