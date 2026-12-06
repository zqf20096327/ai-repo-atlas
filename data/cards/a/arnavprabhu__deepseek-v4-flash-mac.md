# arnavprabhu/deepseek-v4-flash-mac

⭐ 4 · JavaScript · MIT · 推送 2026-10-26 · [GitHub](https://github.com/arnavprabhu/deepseek-v4-flash-mac) · [官网](https://huggingface.co/ISTA-DASLab/DeepSeek-V4.1-Flash-1017-GSQ-RCO-GGUF) · 个人维护

**让超出内存的 DeepSeek MoE 大模型在 Apple Silicon Mac 上本地运行**

本仓库打包了一个修改版的 llama.cpp Metal 运行时：把 DeepSeek-V4.1-Flash（551B MoE，IQ2_XXS 量化）的路由专家权重保留在 SSD 上，将高频专家缓存进 GPU 可见内存区，其余按需流式读取，从而在 64 GB 内存的 Mac 上以 128K 上下文运行该模型。提供 setup 脚本、调优启动预设、带统计面板的 Node.js 控制台，并暴露 OpenAI/Anthropic 兼容 API。仅在 M5 Pro 64 GB 上实测，其他芯片与内存规格标注为未测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 打补丁的 llama.cpp Metal 运行时：专家权重存 SSD、热点专家进 GPU 缓存、按需流式读取
- 支持 8K-128K 上下文，console 可调节推理等级与 n-gram 投机解码
- 运行时暴露 OpenAI 与 Anthropic 兼容 API（/v1）
- 解码 bit 可复现：同一 prompt 每次运行 logits 相同

## 适用场景

- 在 64 GB 内存的 Mac 上本地运行超过内存容量的 MoE 大模型
- 给其他应用提供本地 OpenAI 兼容推理接口
- 复现长上下文（119K token）基准测试

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L10: DeepSeek-V4.1-Flash (1017) GSQ-RCO, quantized to IQ2_XXS, is about 138 GB of weights plus a 110 GB Engram sidecar. 
> L57: - **API:** while the model runs, the console serves it to any OpenAI or Anthropic client (any model name, any key):

## 星数曲线

```mermaid
xychart-beta
    title "arnavprabhu/deepseek-v4-flash-mac 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-06"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-03 3 → 2026-12-06 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `b37072ee6053` · [字段定义](../../DATASET.md)*
