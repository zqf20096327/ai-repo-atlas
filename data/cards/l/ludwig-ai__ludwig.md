# ludwig-ai/ludwig

⭐ 11,797 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/ludwig-ai/ludwig) · [官网](http://ludwig.ai) · 组织维护

**面向开发者的低代码深度学习框架：YAML 配置训练与微调模型**

声明式深度学习框架，通过 YAML 配置文件训练、微调和部署 AI 模型，覆盖 LLM 微调（SFT、DPO/KTO/ORPO/GRPO 对齐、LoRA 系列适配器、量化）、多模态与表格模型（文本/图像/音频/时间序列等 12 种输入模态）。提供分布式训练（Ray、DeepSpeed）、超参优化（Ray Tune、Optuna）、REST API 服务与模型导出（ONNX、SafeTensors）。由 Linux Foundation AI & Data 托管，要求 Python 3.12+，提供 PyPI 安装与预构建 Docker 镜像。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- YAML 配置零样板代码训练/微调模型，含 LLM 对齐训练（DPO、KTO、ORPO、GRPO）
- PEFT 适配器体系：LoRA/DoRA/VeRA 等，多适配器合并与 4/8-bit QLoRA 量化
- 多模态输入：文本、图像、音频、时间序列等 12 种模态与多任务学习
- 生产部署：REST API、vLLM 服务、Ray Serve、KServe、HuggingFace Hub 上传

## 适用场景

- 用 CSV 数据一行命令微调 Llama-3.1 等开源 LLM
- 表格数据分类回归预测的多模态建模
- 分布式集群上训练超内存数据集并做超参搜索
- 导出 ONNX/SafeTensors 模型部署推理服务

## 场景标签

`微调` `强化学习` `模型训练` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L18: Ludwig is a **declarative deep learning framework** that lets you train, fine-tune, and deploy AI models — from LLM
> L31: **Tech stack:** Python 3.12 · PyTorch 2.11+ · Pydantic 2 · Transformers 5 · Ray 2.10+

## 星数曲线

```mermaid
xychart-beta
    title "ludwig-ai/ludwig 星数(近 19 点)"
    x-axis ["2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 11791 --> 11798
    line [11792, 11793, 11796, 11797, 11796, 11793, 11794, 11793, 11794, 11795, 11796, 11795, 11792, 11794, 11793, 11792, 11795, 11797, 11797]
```

2026-11-29 11,792 → 2026-12-28 11,797（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `323d385a71fa` · [字段定义](../../DATASET.md)*
