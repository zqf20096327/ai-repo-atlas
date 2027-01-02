# CrCalin/tephra

⭐ 4 · C++ · MIT · 推送 2026-12-30 · [GitHub](https://github.com/CrCalin/tephra) · 个人维护

**面向单款 AMD GPU 的本地 LLM 推理引擎，提供 OpenAI 兼容服务**

为 NemoChonk Nano 95B A7B（mistral-5-nano）这一个模型、在 Radeon RX 7900 XTX + Zen 4 CPU + 64 GB RAM 这一具体配置上运行的推理引擎：MoE 专家同时放在 RAM 与 VRAM 中混合执行，支持 1,048,576 token 上下文、图片输入、工具调用与推理模式，内置 OpenAI 兼容服务器和离线多语言聊天页面。仅支持 Linux 与该模型格式，约 10,000 行代码，仅在一台机器上运行过，作者声明未经安全审计。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- MoE 专家 GPU/CPU 混合执行，配合推测解码生成回复
- OpenAI 兼容服务器与离线聊天页面（支持十种语言）
- 精确长上下文注意力检索与专家缓存/预取机制
- 支持图片输入、工具调用与 reasoning_effort 设置

## 适用场景

- 在指定 AMD 硬件上本地运行该 95B 模型并获得 OpenAI 兼容接口
- 通过浏览器聊天页面离线对话与监控速度内存
- 作为参照实现移植到相似 Radeon/AVX-512 硬件

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L16: An inference engine for one model on one kind of PC: **NemoChonk Nano 95B A7B** (`mistral-5-nano`) on a **Radeon RX
> L18: The model is 53 GB and the card has 24 GB. The engine writes 178 to 203 tokens per second, reads long prompts at ab
> L71: For other models, or for something ready-made, use llama.cpp or Strata.

## 星数曲线

```mermaid
xychart-beta
    title "CrCalin/tephra 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2027-01-01 4 → 2027-01-02 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `a0d2aeb61567` · [字段定义](../../DATASET.md)*
