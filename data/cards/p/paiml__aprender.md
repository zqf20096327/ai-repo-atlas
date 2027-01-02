# paiml/aprender

⭐ 168 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/paiml/aprender) · [官网](https://paiml.github.io/aprender/) · 组织维护

**纯 Rust 机器学习框架：Rust 开发者本地运行、微调、量化模型**

纯 Rust 实现的机器学习框架，通过 `cargo install aprender` 提供 `apr` 单二进制 CLI，可运行、服务、微调、量化、检查 GGUF、SafeTensors 及自有 .apr 格式模型，同一代码亦作 Rust 库使用。命令覆盖推理（run/chat/serve）、训练（finetune/train/pretrain/distill）、模型操作（convert/quantize/merge/export/compile）、检查与 lint 等 1837 个契约。默认构建仅 CPU，GPU 后端为 feature flag；离线验证层含 W3C SHACL 与 Lean 4 证明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- cargo install 得到单二进制 apr，覆盖推理/训练/量化/检查等阶段
- 支持 GGUF、SafeTensors 与自有 .apr 模型格式，可从 hf:// 拉取模型
- LoRA/QLoRA 微调、知识蒸馏、结构化剪枝训练管线
- 五层离线契约验证：YAML 前后置条件、Lean 4 证明、编译宏、W3C SHACL R1/R2

## 适用场景

- 在本地运行和量化 Hugging Face 上的开源模型
- 对模型做微调、蒸馏、剪枝等训练操作
- 离线验证模型产物的完整性与契约合规性

## 场景标签

`微调` `模型量化` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L8: Next-generation ML framework in pure Rust — `cargo install aprender` for the `apr` CLI
> L24: A machine-learning framework in pure Rust. One `cargo install` gives you `apr`, a single binary that runs, serves, 
> L60: |Inference|`apr run`, `apr chat`, `apr serve`|

## 星数曲线

```mermaid
xychart-beta
    title "paiml/aprender 星数(近 14 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-13", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-26", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 142 --> 169
    line [144, 145, 146, 149, 150, 151, 154, 155, 156, 157, 158, 161, 167, 167]
```

2026-12-03 144 → 2027-01-02 167（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `ddca2bccacbc` · [字段定义](../../DATASET.md)*
