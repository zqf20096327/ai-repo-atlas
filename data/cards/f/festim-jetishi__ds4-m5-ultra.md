# festim-jetishi/ds4-m5-ultra

⭐ 4 · C · MIT · 推送 2026-11-26 · [GitHub](https://github.com/festim-jetishi/ds4-m5-ultra) · 个人维护

**为 Mac Studio M5 Ultra 调优 ds4 本地推理的 Metal 4/KV cache 优化补丁集**

基于 antirez/ds4（DwarfStar，commit 5379c1c）的 19 个提交的优化分支：提供 Metal 4 解码与 prefill 内核、DSpark + 6-gram PLD 无损推测解码、智能 KV cache（A44）与 6 路 1M token 驻留上下文支持，针对 Mac Studio M5 Ultra（80 核 GPU、256 GiB 统一内存）上的 DeepSeek V4.1 Flash。README 给出各场景实测输出速度、内存占用数据，通过 git clone 源码 make 编译运行，并提供 256 GiB 机型的 launchd 部署脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Metal 4 解码/prefill 内核与位精确 BF16 index_cache
- DSpark + 6-gram PLD 无损推测解码，100% 精确采样
- 6 个并发 1,048,576-token 驻留上下文槽位
- A44 磁盘 KV cache（3,192 B/tok）与 0.1 ms 级会话回退

## 适用场景

- 在 256 GiB Mac Studio 上本地运行 DeepSeek V4.1 Flash
- 对大型 Rust 仓库做长上下文代码编辑与重构
- 需要多个 1M 上下文会话并发驻留的本地推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: Lossless Metal 4, KV-cache, and speculative-decoding optimizations for `antirez/ds4` (DwarfStar, based on `5379c1c`)
> L31: ## What's Inside (19 Commits on `antirez/ds4`)

## 星数曲线

```mermaid
xychart-beta
    title "festim-jetishi/ds4-m5-ultra 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-12-05", "2026-12-12"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-11-29 3 → 2026-12-12 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `7c0828f34e58` · [字段定义](../../DATASET.md)*
