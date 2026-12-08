# paiml/aprender

⭐ 150 · Rust · MIT · 推送 2026-12-08 · [GitHub](https://github.com/paiml/aprender) · [官网](https://paiml.github.io/aprender/) · 组织维护

**纯 Rust 的机器学习框架与 CLI：运行/训练/量化/检查模型**

以 `cargo install aprender` 安装后得到单一二进制 `apr`，可运行、推理服务、微调、量化、合并、导出与检查 GGUF、SafeTensors 及自有 .apr 格式模型，同一代码也可作为 Rust 库使用。命令覆盖推理、训练（LoRA/QLoRA、蒸馏）、模型操作、性能分析、GPU 状态、注册表与可观测性等阶段；`apr serve` 暴露 OpenAI 风格的 chat completions 端点。默认构建仅 CPU，GPU 后端为 feature flag；README 注明部分命令尚未在当前版本可用。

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

- 单一二进制覆盖推理、训练、量化、转换、检查与基准测试等约百个子命令
- 支持 GGUF、SafeTensors 与自有 .apr 格式的读取与互转
- 从 Hugging Face 拉取模型自动下载并缓存
- OpenAI 风格的本地推理服务端点与 MCP 服务器

## 适用场景

- 在本地以命令行运行和对话 Hugging Face 上的开源模型
- 对模型做量化、剪枝、蒸馏等训练后处理
- 搭建本地 OpenAI 风格推理端点
- 检查、验证与对比模型文件

## 场景标签

`微调` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L17: A machine-learning framework in pure Rust. One `cargo install` gives you `apr`, a single binary that runs, serves, 
> L53: |Inference|`apr run`, `apr chat`, `apr serve`|
> L102: |`apr code`|Sovereign AI coding assistant — all inference local via realizar (PMAT-182)|

## 星数曲线

```mermaid
xychart-beta
    title "paiml/aprender 星数(近 10 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 139 --> 151
    line [140, 141, 142, 143, 144, 145, 146, 149, 150, 150]
```

2026-11-08 140 → 2026-12-08 150（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `d88babe59732` · [字段定义](../../DATASET.md)*
