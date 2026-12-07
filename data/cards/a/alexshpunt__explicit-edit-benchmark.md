# alexshpunt/explicit-edit-benchmark

⭐ 39 · JavaScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/alexshpunt/explicit-edit-benchmark) · [官网](https://huggingface.co/spaces/alexshpunt/benchmark-explorer) · 个人维护

**评测编码 agent 文件编辑能力的基准：226 个字节级校验任务**

包含两套基准：Explicit Edit 1.0 用 226 个确定性、字节级精确校验的编辑任务（替换/插入/删除/复制/移动、大文件、Unicode 边界情形）测量编码 agent 与 harness 的编辑准确度；Multi-Agent 版让最多 25 个 agent 同时编辑同一生成的 C++ 文件，通过隔离与共享两次运行计算 precision、resilience、integrity 与 final 四项指标。面向基准贡献者与 harness 开发者，结果提交至 Hugging Face 数据集并进入公开排行榜，区分 verified 与 unverified 观测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 226 个确定性编辑任务，逐字节校验验证结果
- Multi-Agent 场景：最多 25 个 agent 同时编辑一个文件，避免冲突由 harness 自行处理
- trap/control 变体设计，隔离单类编辑失误方式
- 支持本地观测与官方观测两种提交模式，内置 10 个 CLI 适配器

## 适用场景

- 测量自己的 coding agent 或 harness 的文件编辑准确度
- 对比不同模型在相同编辑任务上的表现
- 测试 harness 在多 agent 并发编辑下的抗干扰能力

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L92: Explicit Edit (`explicit-edit`) is an open benchmark for measuring how accurately
> L93: coding agents and agent harnesses edit files across **226 deterministic,
> L94: byte-exact tasks**.

## 星数曲线

```mermaid
xychart-beta
    title "alexshpunt/explicit-edit-benchmark 星数(近 5 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-27", "2026-12-07"]
    y-axis "stars" 37 --> 41
    line [40, 39, 38, 39, 39]
```

2026-11-07 40 → 2026-12-07 39（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `2ed7a42414c8` · [字段定义](../../DATASET.md)*
