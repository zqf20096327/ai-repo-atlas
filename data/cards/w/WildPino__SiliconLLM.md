# WildPino/SiliconLLM

⭐ 18 · C · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/WildPino/SiliconLLM) · 个人维护

**面向消费级 CPU 的原生 LLM 架构研究项目与 C 推理引擎**

围绕 CPU 缓存层级设计的大语言模型架构研究：常驻 L3 缓存的三值稀疏 SSM 核心，加上稀疏检索与粒度 MoE 层承载总知识容量。项目以预注册实验推进，全部测量在 Zen 2（Ryzen 5 3600X）上完成，产出单二进制 C 推理引擎，单线程达 176→848 tokens/秒。README 明确声明这是研究项目而非成品，质量验证停留在约 8.3M 参数的 TinyStories 沙盒规模，128K 上下文为目标设计且未完成端到端验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 三值 1.58-bit 权重内核（pshufb 字节 LUT），与标量参考位精确一致
- dReLU 激活稀疏 + 时间一致性正则形成块结构可跳过单元
- 两阶段 IVF-PQ 检索层在 128K 条目索引上单查询约 18 µs
- fp32 参考核心作为永久回归基准，优化须先通过一致性门

## 适用场景

- 在没有 GPU 的消费级 CPU 上做本地 LLM 推理实验
- 研究缓存感知的模型架构与稀疏化训练方法
- 复现或扩展预注册的低比特内核基准

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: ### A CPU-native LLM, co-designed for the memory wall
> L24: - a small, **always-on "thinking" core** — an SSM (state-space) backbone with a ternary, sparse MLP, sized to live 
> L78: The point of every probe above is this: a single-binary **C inference engine** that implements the validated archit

## 星数曲线

```mermaid
xychart-beta
    title "WildPino/SiliconLLM 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-21", "2026-12-23"]
    y-axis "stars" 16 --> 19
    line [17, 18, 18]
```

2026-12-04 17 → 2026-12-23 18（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `826e074bf7a6` · [字段定义](../../DATASET.md)*
