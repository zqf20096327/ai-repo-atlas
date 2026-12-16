# paiml/aprender

⭐ 154 · Rust · MIT · 推送 2026-12-16 · [GitHub](https://github.com/paiml/aprender) · [官网](https://paiml.github.io/aprender/) · 组织维护

**Rust 单二进制 ML 运行时：运行/训练/量化/检查模型**

纯 Rust 实现的机器学习框架，cargo install 后得到单一二进制 `apr`，可对 GGUF、SafeTensors 及自有 .apr 格式的模型执行推理、服务、微调、量化、合并、导出与检查，同一代码亦以 Rust 库形式提供。默认仅 CPU 构建，GPU、训练与可视化作为 feature flag。命令面覆盖推理、训练（LoRA/QLoRA、蒸馏、剪枝）、模型运维、profile、MCP server 与 OpenAI 风格推理端点；README 注明部分首跑命令在当前版本尚未实现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 单二进制 `apr` 覆盖运行/训练/量化/合并/导出/检查等 1800+ contract 对应的子命令
- 支持 GGUF、SafeTensors 与自有 .apr 三种模型格式互转
- 内置 MCP server 与 OpenAI 风格 chat completions 推理端点
- 默认 CPU 构建，GPU（cuda/ptx）为可选 feature flag

## 适用场景

- 本地命令行拉取并运行 Hugging Face 上的模型
- 对模型做量化、蒸馏、LoRA 微调与质量检查
- 搭建 OpenAI 兼容的本地推理服务端点

## 场景标签

`微调` `模型量化` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L17: A machine-learning framework in pure Rust. One `cargo install` gives you `apr`, a single binary that runs, serves, 
> L53: |Inference|`apr run`, `apr chat`, `apr serve`|
> L189: `apr serve` exposes an OpenAI-style chat completions endpoint:

## 星数曲线

```mermaid
xychart-beta
    title "paiml/aprender 星数(近 11 点)"
    x-axis ["2026-11-17", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-13", "2026-12-14", "2026-12-16"]
    y-axis "stars" 140 --> 155
    line [141, 142, 143, 144, 145, 146, 149, 150, 151, 154, 154]
```

2026-11-17 141 → 2026-12-16 154（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `68d1a2cfba0a` · [字段定义](../../DATASET.md)*
