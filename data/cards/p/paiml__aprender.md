# paiml/aprender

⭐ 157 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/paiml/aprender) · [官网](https://paiml.github.io/aprender/) · 组织维护

**纯 Rust 的机器学习框架与 CLI，运行/训练/量化模型**

以 cargo install 分发的纯 Rust 机器学习框架，安装后提供单一二进制 apr，可在 GGUF、SafeTensors 与自有 .apr 格式上运行、服务、微调、量化与检查模型，同时以 Rust 库形式提供同一套代码。命令覆盖推理（run/chat/serve）、训练（finetune/train/pretrain/distill）、模型操作（convert/quantize/merge）、检查与性能剖析、注册表管理等约百个子命令。默认构建仅支持 CPU，GPU 后端与训练/可视化功能通过 feature flag 开启；README 注明部分命令在当前版本尚不可用。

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

- 单二进制 apr 覆盖推理、训练、量化、导出、注册表等阶段
- 支持 GGUF、SafeTensors 与自有 .apr 模型格式
- 默认 CPU 构建，CUDA/GPU 后端为可选 feature flag
- 内置 MCP server、RAG 管线与模型加密等扩展命令

## 适用场景

- 在 Rust 项目中以库或 CLI 方式运行和检查本地模型
- 对 Hugging Face 模型做量化、蒸馏与 LoRA 微调
- 通过 apr serve 部署本地推理服务
- 审计与 lint 各类模型/训练观测数据格式

## 场景标签

`RAG` `微调` `模型量化` `推理引擎` · 领域:知识与检索

## 证据(README 行号)

> L17: A machine-learning framework in pure Rust. One `cargo install` gives you `apr`, a single binary that runs, serves, 
> L53: |Inference|`apr run`, `apr chat`, `apr serve`|
> L103: |`apr code`|Sovereign AI coding assistant — all inference local via realizar (PMAT-182)|

## 星数曲线

```mermaid
xychart-beta
    title "paiml/aprender 星数(近 13 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-13", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-25"]
    y-axis "stars" 141 --> 158
    line [142, 143, 144, 145, 146, 149, 150, 151, 154, 155, 156, 157, 157]
```

2026-11-26 142 → 2026-12-25 157（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `85d840e47d84` · [字段定义](../../DATASET.md)*
