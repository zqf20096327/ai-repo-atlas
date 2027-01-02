# paiml/aprender

⭐ 167 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/paiml/aprender) · [官网](https://paiml.github.io/aprender/) · 组织维护

**纯 Rust 的机器学习框架与模型运行/训练 CLI**

以 Rust 库与 `apr` 单二进制 CLI 两种形式提供的机器学习框架：一条 cargo install 命令安装后即可运行、服务、微调、量化与检查 GGUF、SafeTensors 及自有 .apr 格式模型。命令覆盖推理、LoRA/QLoRA 微调、蒸馏、剪枝、模型转换合并导出、嵌入与重排序、RAG 管线等。默认 CPU 构建，GPU 后端与训练/可视化组件为可选 feature flag。另以五层契约（YAML 前后置条件、Lean 4 证明、W3C SHACL 等）做离线 fail-closed 验证。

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

- 单二进制 `apr` 覆盖推理、训练、量化、检查、评测等百余个子命令
- 支持 GGUF、SafeTensors 与自有 .apr 模型格式互转
- 默认 CPU 构建，CUDA 等 GPU 后端为可选 feature flag
- 五层契约验证：YAML 前后置条件、Lean 4 证明、编译器宏、SHACL Core/SPARQL

## 适用场景

- 在本地命令行下载并运行 Hugging Face 上的语言模型
- 对模型做 LoRA/QLoRA 微调与量化压缩
- 离线验证模型完整性与构建能力边界

## 场景标签

`微调` `模型量化` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L24: A machine-learning framework in pure Rust. One `cargo install` gives you `apr`, a single binary that runs, serves, 
> L60: |Inference|`apr run`, `apr chat`, `apr serve`|
> L102: |`apr finetune`|Fine-tune model with LoRA/QLoRA (GH-244)|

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `74cd40eec831` · [字段定义](../../DATASET.md)*
