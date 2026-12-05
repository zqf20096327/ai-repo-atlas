# paiml/aprender

⭐ 146 · Rust · MIT · 推送 2026-12-04 · [GitHub](https://github.com/paiml/aprender) · [官网](https://paiml.github.io/aprender/) · 组织维护

**纯 Rust 的机器学习框架与 CLI：本地推理、训练、量化到发布**

以单个 apr 二进制与 cargo install 交付的纯 Rust ML 框架，覆盖推理（run/chat/serve REST API）、训练（train/finetune/distill）、模型操作（quantize/convert/export）、性能分析与模型注册发布。支持从 HuggingFace 拉取 safetensors 与 GGUF 模型，默认 CPU 编译，CUDA 为可选 feature。README 用 YAML 契约对文档中的数字做漂移检查，部分能力按版本标注为尚未全部可用。面向 Rust 开发者与需要在本地运行/训练模型的使用者。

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

- 单一 apr 二进制覆盖 115 条 CLI 命令（推理/训练/量化/剖析/发布）
- 支持拉取并运行 HuggingFace safetensors 与 GGUF 格式模型，含 REST serve
- 默认 CPU 编译，CUDA 经 --features cuda 启用
- YAML provable contracts 与脚本对 README 数字做漂移校验

## 适用场景

- 在本地命令行拉取、运行和量化 Qwen 系列 LLM
- 用 Rust 库做回归、树模型、聚类、PCA 等经典 ML 任务
- 起一个 OpenAI 风格 /v1/chat/completions 的本地服务
- 训练后导出 GGUF 并发布到 HuggingFace Hub

## 场景标签

`模型量化` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L36: A complete ML framework in pure Rust. One `cargo install`, one `apr` binary,
> L112: |**Inference**|`apr run`, `apr chat`, `apr serve`|
> L118: |**GPU**|`apr gpu`, `apr parity`, `apr ptx`|

## 星数曲线

```mermaid
xychart-beta
    title "paiml/aprender 星数(近 8 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-10", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-04", "2026-12-05"]
    y-axis "stars" 136 --> 147
    line [137, 140, 141, 142, 143, 144, 145, 146]
```

2026-11-02 137 → 2026-12-05 146（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `60ec76997aa9` · [字段定义](../../DATASET.md)*
