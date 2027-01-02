# poisonxa16/pxa

⭐ 153 · JavaScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/poisonxa16/pxa) · [官网](https://pxanetwork.com) · 个人维护

**在旧款 NVIDIA 显卡上本地运行大模型的推理引擎**

面向 NVIDIA Pascal/Volta 等旧架构显卡（Tesla P100、V100、GTX 10 系列、RTX 20-40）的本地 LLM 推理引擎，自带桌面控制端，提供一键选择模型、按显卡自动配置参数、OpenAI 兼容 API 与 Anthropic API，支持长上下文（官方称最高千万级 token）、双卡并行、ChatML 量化文件（gguf）与文件修改加速。提供 Linux、Windows 与 Docker 版本，模型文件发布在 Hugging Face。README 大量内容为各显卡型号的吞吐速度表与同类引擎的对比测量。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 针对 Tesla P100/V100、GTX 10、RTX 20-40 显卡提供逐卡型的配置与模型文件对照表
- 提供 OpenAI 兼容接口（chat/completions/responses/embeddings）与 Anthropic 接口
- 支持双卡并行（layer split）与单 16GB 卡运行 95B 模型（部分权重驻留内存）
- 长上下文模式 Horizon：官方称最高百万级自动/千万级手动 token

## 适用场景

- 在只有 Tesla P100/V100 的旧工作站上本地跑 35B 级别模型
- 本地起 OpenAI 兼容 API 给自己的工具或客户端接入
- 在单卡上对整个代码库做长上下文阅读与代码修改

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: **Your old NVIDIA card runs a 35B model at 81 to 190 tokens a second.** You read about 5 a second. PXA is a free eng
> L66: |How you chat|Desktop app (Control)|Browser chat page|Desktop app and command line|Desktop app|Browser page|Command
> L73: |Interfaces for your tools|OpenAI (chat, completions, responses, embeddings) and Anthropic|OpenAI and Anthropic|Ope

## 星数曲线

```mermaid
xychart-beta
    title "poisonxa16/pxa 星数(近 5 点)"
    x-axis ["2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 143 --> 152
    line [144, 146, 149, 151, 151]
```

2026-12-28 144 → 2027-01-02 151（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `a6dadb6fdb5a` · [字段定义](../../DATASET.md)*
