# huggingface/tokbench

⭐ 17 · Rust · Apache-2.0 · 推送 2026-11-24 · [GitHub](https://github.com/huggingface/tokbench) · 组织维护

**分词器实现的公平基准测试框架，统一计时并校验输出**

对多种 tokenizer 实现做统一测量的基准框架：每引擎一个适配器目录，同一计时循环分方向测量 encode/decode/latency/scaling/memory/crate-size 六类指标，输出 JSON 并附单文件 dashboard。机制上以 FNV-1a 哈希校验各引擎 id 是否与参考一致，不一致标记 differ 且不参与排名；词表加载不计时、默认单线程、额外开销需披露。语料库公开于 Hugging Face，可经 hf-jobs 在云端复现运行。以 Apache-2.0 许可发布，各引擎保留自身许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- id 校验门：哈希不一致的引擎结果标记 differ 且不排名
- 六类测量族：encode/decode/latency/scaling/memory/crate-size
- 控制 pretoken 重复率的 recurrence 测量，揭示缓存对吞吐的影响
- hf-jobs 固定数据版本的可复现云端运行

## 适用场景

- 为自研分词器实现获取与其他引擎可比的吞吐/延迟数据
- 按语料重复率评估分词器缓存带来的真实收益
- 校验多个分词器对同一模型产出一致的 token id

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L10: A fair benchmark of tokenizer implementations. One folder per engine, one
> L83: `tokbench` runs the full matrix; `tokbench measure <family>` runs one.
> L183: `hf-jobs/` runs the benchmark in an immutable container against a

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/tokbench 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-18", "2026-12-31", "2027-01-02"]
    y-axis "stars" 14 --> 18
    line [15, 16, 17, 17]
```

2026-12-03 15 → 2027-01-02 17（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `5189eb26c371` · [字段定义](../../DATASET.md)*
