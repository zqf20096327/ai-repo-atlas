# paiml/aprender

⭐ 167 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/paiml/aprender) · [官网](https://paiml.github.io/aprender/) · 组织维护

**纯 Rust 单二进制 ML 框架：运行/训练/量化/检查模型**

以纯 Rust 实现的机器学习框架，`cargo install` 后得到单一 `apr` 命令行二进制，同时以 Rust 库形式发布。功能覆盖模型运行、推理服务、微调（LoRA/QLoRA）、蒸馏、量化、合并、格式转换、检查与评测；支持 GGUF、SafeTensors 及自有 .apr 格式，可从 Hugging Face 拉取模型。默认 CPU 构建，GPU 与训练/可视化能力为 feature flags。带 1837 条契约的五层离线验证体系（含 Lean 4 证明与 SHACL），部分首跑命令标注尚未全部实现。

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

- 单二进制 `apr` 覆盖推理、服务、微调、量化、合并、导出等模型全流程命令
- 支持 GGUF、SafeTensors 与自有 .apr 模型格式互转
- 五层契约验证：YAML 前后置条件、Lean 4 证明、编译宏、SHACL Core/SPARQL，离线字节确定性
- MCP server、TUI 监控、Roofline 剖析与 GPU/CPU parity 检查等配套工具

## 适用场景

- 在无 Python 依赖的环境用纯 Rust 工具链运行和微调模型
- 对本地模型做量化、合并、分片与完整性校验
- 从 Hugging Face 拉取模型并本地推理或蒸馏

## 场景标签

`微调` `模型量化` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L24: A machine-learning framework in pure Rust. One `cargo install` gives you `apr`, a single binary that runs, serves, 
> L54: `apr run` downloads the model, caches it and generates. `apr list` shows what is cached and `apr rm` removes it. Th
> L60: |Inference|`apr run`, `apr chat`, `apr serve`|

## 星数曲线

```mermaid
xychart-beta
    title "paiml/aprender 星数(近 13 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-13", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-26", "2026-12-31", "2027-01-01"]
    y-axis "stars" 142 --> 169
    line [144, 145, 146, 149, 150, 151, 154, 155, 156, 157, 158, 161, 167]
```

2026-12-02 144 → 2027-01-01 167（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `ee891eef9e65` · [字段定义](../../DATASET.md)*
