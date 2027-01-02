# chris-ch/llama2.hs

⭐ 5 · Haskell · MIT · 推送 2026-12-28 · [GitHub](https://github.com/chris-ch/llama2.hs) · 个人维护

**单文件纯 Haskell 的 Llama 2 推理实现**

Andrej Karpathy 的 llama2.c 的 Haskell 移植：整个程序（tokenizer、transformer、采样、多线程）位于一个 Main.hs 文件，无自有 C 代码、不需要 LLVM，SIMD 由 GHC 原生代码生成器生成。提供 temperature/top-p/seed/threads 等推理参数，固定 seed 时输出可复现，并与 llama2.c 在每次改动时核对输出一致性。提供 Linux x86-64 预编译 release、cabal 源码构建与 GitHub Codespaces 三种运行途径，附带与 C 版本的性能对比脚本（需 gcc、Python 3 与 llama2.c 克隆）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单文件 Main.hs 包含 tokenizer、transformer、采样与线程实现
- 使用 GHC 9.12 起的 128-bit SIMD，无需 LLVM
- 与 llama2.c 相同设置与 seed 时输出相同文本
- 提供 make compare/bench 性能对比与可复现输出模式

## 适用场景

- 在没有 C 代码参与的情况下本地运行小型 Llama 2 模型生成文本
- 对比 Haskell 与 C 实现的单线程/多线程推理性能
- 通过固定 seed 复现同一份生成文本

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: Have you ever wanted to inference a baby Llama 2 model in pure Haskell? No? Well, now you can!
> L11: - **One file.** The whole program is in Main.hs: tokenizer, transformer, sampling and threads.
> L60: cabal run -- llama2 --model-file data/stories15M.bin --temperature 0.8 --steps 256 "In that little town"

## 星数曲线

```mermaid
xychart-beta
    title "chris-ch/llama2.hs 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-31 4 → 2027-01-02 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `cdb3cbe258c1` · [字段定义](../../DATASET.md)*
