# nireknj/llama-from-scratch

⭐ 4 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/nireknj/llama-from-scratch) · 个人维护

**用原始 PyTorch 算子从零实现 LLaMA 风格 Transformer 的教学库**

以 nn.Parameter 与原始张量运算实现 decoder-only Transformer 全套组件：RMSNorm、RoPE、SwiGLU、GQA、KV-Cache，以及自实现 AdamW 优化器与 BPE/字符分词器，不使用 nn.Transformer 等高层模块。提供 18 个数值一致性单元测试验证各组件与参考公式/PyTorch 实现的对齐，并在 TinyShakespeare 上给出架构消融与 KV-Cache 延迟/显存基准。面向学习 Transformer 内部机制的开发者，仅支持源码安装运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 全部核心组件（Linear/RMSNorm/RoPE/SwiGLU/GQA/KVCache/AdamW）用原始 PyTorch 算子实现，不用高层模块
- 18 个数值一致性测试，验证各组件与解析式/PyTorch 参考实现的对齐
- KV-Cache 与无缓存前向的逐位等价验证（torch.equal）与延迟/显存基准
- 5 种架构变体的消融研究，统一训练预算与种子

## 适用场景

- 逐组件理解 LLaMA 架构（RoPE/RMSNorm/SwiGLU/GQA）的数学细节
- 在小数据集上训练并做自回归文本生成实验
- 复现架构消融与 KV-Cache 基准结果

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L8: A clean, modular, from-scratch PyTorch implementation of a modern decoder-only Transformer architecture (**RoPE + RM
> L40:  - Autoregressive generation supporting **KV-cached prefill + incremental decode**, **temperature**, **top-$k$**, a

## 星数曲线

```mermaid
xychart-beta
    title "nireknj/llama-from-scratch 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-30", "2027-01-02"]
    y-axis "stars" 3 --> 6
    line [5, 4, 4]
```

2026-12-16 5 → 2027-01-02 4（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `ac5f14980547` · [字段定义](../../DATASET.md)*
