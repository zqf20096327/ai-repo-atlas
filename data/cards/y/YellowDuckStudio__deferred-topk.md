# YellowDuckStudio/deferred-topk

⭐ 18 · Metal · MIT · 推送 2026-12-18 · [GitHub](https://github.com/YellowDuckStudio/deferred-topk) · 个人维护

**面向 Apple silicon 的 Gemma 3 270M 延迟验证批量解码器**

针对 Apple silicon 的批量-1 解码器，每个输出位置返回生成文本、token ID 与 50 个最高 FP32 分数；索引提出候选 token、transformer 推进、验证器复用词表矩阵批量核验最多 64 个位置，token 被改写时重算后缀。附离线结果校验脚本（仅需 Python 3.11 与 NumPy）与 reproduction/ 基准构建。运行需 arm64 Python 3.11、macOS 15+、Xcode CLT 与 Apple GPU；输入上限 128 token。代码 MIT 许可，论文 LaTeX 源为版权保留。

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

- 延迟验证路径复用词表矩阵，批量核验最多 64 个位置
- 每个输出位置返回 50 个最高 FP32 分数
- 提供离线结果校验脚本，无需模型或 GPU
- reproduction/ 含对比方法、基准脚本与论文 LaTeX 源

## 适用场景

- 在 Apple silicon 上以批量-1 方式运行 Gemma 3 270M 并获取 top-50 分数
- 复现论文中延迟验证吞吐量与逐位一致性测量
- 离线核验已保存的测量 CSV 与随机调度

## 场景标签

 · 领域:LLM 推理/研究

## 证据(README 行号)

> L5: A batch-one decoder for Apple silicon. It returns generated text, token IDs and the 50 highest FP32 scores at every 
> L33: Use native arm64 Python 3.11, macOS 15 or later, Xcode Command Line Tools and a compatible Apple GPU. The tested se

## 星数曲线

```mermaid
xychart-beta
    title "YellowDuckStudio/deferred-topk 星数(近 4 点)"
    x-axis ["2026-12-21", "2026-12-24", "2027-01-01", "2027-01-02"]
    y-axis "stars" 17 --> 21
    line [20, 19, 18, 18]
```

2026-12-21 20 → 2027-01-02 18（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `fab53bc60443` · [字段定义](../../DATASET.md)*
