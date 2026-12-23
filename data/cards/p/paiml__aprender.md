# paiml/aprender

⭐ 157 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/paiml/aprender) · [官网](https://paiml.github.io/aprender/) · 组织维护

**纯 Rust 的 ML 框架，一条命令运行/训练/量化模型**

纯 Rust 实现的机器学习框架，以库和 CLI（apr）两种形态发布。单个 cargo install 提供 1837 个契约对应的全套命令：推理与 serve、LoRA/QLoRA 微调、蒸馏、剪枝、量化、模型格式转换（GGUF/SafeTensors/.apr）、校验与 lint、性能剖析、模型发布到 Hugging Face。默认 CPU 构建，CUDA 等为 feature flags。README 注明部分命令尚未在当前版本可用，由 issue #7477 跟踪。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 单二进制 apr 覆盖推理、训练、量化、转换、审计全流程
- 支持 GGUF、SafeTensors 与自有 .apr 格式的读入与转换
- 从 Hugging Face 拉取并缓存模型，可直接运行 hf:// 模型
- 默认 CPU 构建，GPU（CUDA/PTX）与可视化均为可选 feature

## 适用场景

- 在本地用命令行运行和调试 Hugging Face 上的开源模型
- 对模型做量化、蒸馏、剪枝后再部署
- 以 Rust 库形式在自己的项目中集成 ML 能力
- 审计/校验模型文件与训练观测数据的格式合规性

## 场景标签

`微调` `模型量化` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L17: A machine-learning framework in pure Rust. One `cargo install` gives you `apr`, a single binary that runs, serves, 
> L53: |Inference|`apr run`, `apr chat`, `apr serve`|
> L54: |Training|`apr finetune`, `apr train`, `apr pretrain`, `apr distill`|

## 星数曲线

```mermaid
xychart-beta
    title "paiml/aprender 星数(近 14 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-13", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23"]
    y-axis "stars" 140 --> 158
    line [141, 142, 143, 144, 145, 146, 149, 150, 151, 154, 155, 156, 157, 157]
```

2026-11-24 141 → 2026-12-23 157（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `edf5d71a3a0a` · [字段定义](../../DATASET.md)*
