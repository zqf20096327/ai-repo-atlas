# mikan-919/galois

⭐ 15 · Rust · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/mikan-919/galois) · [官网](https://doi.org/10.5281/zenodo.25142663) · 个人维护

**面向科研的 O(1) 内存语言模型架构 Rust+CUDA 实验引擎**

零外部依赖 Rust crate 与自写 CUDA C++ 内核组成的架构研究引擎，统一承载三个子模块：ICENet（无分词器字节级语言模型）、MES-MoE（异构 KV+Householder 路由的 4 专家 MoE）、MES-KV（固定容量逐出槽库的显式 Softmax KV 检索）。各子模块对应已发布的预印本（提供 DOI、TeX、Zenodo 工件），README 给出 BPB 基准、吞吐与内存占用数据及 nix+cargo 复现命令，基准环境为单张 RTX 5060 Ti。以 MIT OR Apache-2.0 双开源许可发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ICENet：UTF-8 DFA 无分词器字节级 LM，状态 1.44–11.28 MiB
- MES-MoE：4 专家 CUDA 路由，128K 上下文下 6–8 MB 运行时状态
- MES-KV：SMEM64 自定义 CUDA 内核，128K 下 KV 内存 5–8 MB
- 三个子模块各有 DOI 预印本与验证/复现命令

## 适用场景

- 复现 O(1) 状态语言模型的基准实验（verify/all 命令）
- 研究无分词器字节级建模与 KV 逐出槽库机制
- 在消费级 GPU 上训练 38M–260M 规模实验模型

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L7: **Project Galois (`galois-rs`)** is a zero-external-crate Rust + custom CUDA C++ architectural R&D engine for strict
> L11: |**III. ICENet**|Tokenizer-free UTF-8 DFA + MDL `ICENet-Toll` + $O(1)$ `[SWA, QAKS DTPR-H, MES-KV]` Trunk + 4-Slot 

## 星数曲线

```mermaid
xychart-beta
    title "mikan-919/galois 星数(近 5 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-21", "2026-12-24", "2026-12-26"]
    y-axis "stars" 9 --> 16
    line [10, 13, 14, 15, 15]
```

2026-12-14 10 → 2026-12-26 15（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `d10a9d9c8121` · [字段定义](../../DATASET.md)*
