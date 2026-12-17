# paiml/aprender

⭐ 155 · Rust · MIT · 推送 2026-12-17 · [GitHub](https://github.com/paiml/aprender) · [官网](https://paiml.github.io/aprender/) · 组织维护

**纯 Rust 机器学习框架与模型运行 CLI（apr）：运行、微调、量化、检查模型**

以 cargo install 提供的单二进制工具 apr 与 Rust 库两种形态发布，覆盖模型推理（run/chat/serve，暴露 OpenAI 风格端点）、训练（finetune/train/pretrain/distill）、模型操作（convert/quantize/merge/export）、检查与评测（inspect/validate/bench/eval）等 1800+ 契约对应的大量子命令。支持 GGUF、SafeTensors 与自有 .apr 格式，可从 Hugging Face 拉取模型缓存。默认构建为 CPU，GPU 后端与训练、可视化扩展为 feature flags；README 注明部分首跑命令在当前版本尚未全部可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 单二进制 apr 覆盖推理、训练、量化、检查、评测等阶段命令
- 支持 GGUF、SafeTensors 与自有 .apr 模型格式并可发布到 Hugging Face Hub
- 提供 MCP server（apr mcp）与 OpenAI 风格 chat completings 推理服务端点
- 默认 CPU 构建，CUDA 为可选 feature flag

## 适用场景

- 在纯 Rust 环境下本地运行和微调 LLM
- 对 GGUF/SafeTensors 模型做量化、合并与格式转换
- 通过 CLI 对模型做基准测试与困惑度评测

## 场景标签

`模型评测` `微调` `模型量化` · 领域:评测与运维

## 证据(README 行号)

> L17: A machine-learning framework in pure Rust. One `cargo install` gives you `apr`, a single binary that runs, serves, 
> L53: |Inference|`apr run`, `apr chat`, `apr serve`|

## 星数曲线

```mermaid
xychart-beta
    title "paiml/aprender 星数(近 11 点)"
    x-axis ["2026-11-18", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-13", "2026-12-14", "2026-12-17"]
    y-axis "stars" 140 --> 155
    line [141, 142, 143, 144, 145, 146, 149, 150, 151, 154, 154]
```

2026-11-18 141 → 2026-12-17 154（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `fd56fb22aba7` · [字段定义](../../DATASET.md)*
