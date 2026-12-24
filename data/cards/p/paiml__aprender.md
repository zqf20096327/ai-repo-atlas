# paiml/aprender

⭐ 157 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/paiml/aprender) · [官网](https://paiml.github.io/aprender/) · 组织维护

**纯 Rust 实现的机器学习框架与单二进制模型工具 apr**

以 Rust 库和 cargo 安装的单二进制 CLI 形式提供，覆盖模型运行、推理服务、微调、量化、合并、导出、检查与剖析等环节，支持 GGUF、SafeTensors 与自有 .apr 格式，可从 Hugging Face 拉取模型。默认构建为 CPU，GPU 后端与训练、可视化扩展为 feature flags。提供 MCP 服务器、终端 UI、训练实验管理及大量 lint 子命令。README 注明部分命令尚未在当前版本实现。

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

- 单二进制 apr 覆盖推理、训练、量化、模型检查等 180+ 子命令
- 支持 GGUF、SafeTensors、.apr 格式与 hf:// 拉取模型
- 内置 LoRA/QLoRA 微调、蒸馏、剪枝与训练监控（TUI）
- 提供 MCP 服务器与本地推理编码助手（apr code）

## 适用场景

- 在 Rust 项目中以库形式集成机器学习能力
- 用命令行完成模型下载、量化、微调与评估流程
- 本地运行模型进行聊天与推理服务

## 场景标签

`微调` `模型量化` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L17: A machine-learning framework in pure Rust. One `cargo install` gives you `apr`, a single binary that runs, serves, 
> L53: |Inference|`apr run`, `apr chat`, `apr serve`|
> L95: |`apr finetune`|Fine-tune model with LoRA/QLoRA (GH-244)|

## 星数曲线

```mermaid
xychart-beta
    title "paiml/aprender 星数(近 14 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-13", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-24"]
    y-axis "stars" 140 --> 158
    line [141, 142, 143, 144, 145, 146, 149, 150, 151, 154, 155, 156, 157, 157]
```

2026-11-25 141 → 2026-12-24 157（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `45bf538d3267` · [字段定义](../../DATASET.md)*
