# MakazhanAlpamys/Soup

⭐ 11,389 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/MakazhanAlpamys/Soup) · [官网](https://trysoup.dev) · 个人维护

**一条命令微调 LLM 的 CLI：4 GB GPU 上训练 8B 模型**

以 YAML 配置驱动的 LLM 微调与后训练命令行工具，覆盖 SFT/DPO/KTO/ORPO 等任务、LoRA/QLoRA 量化、数据格式自动检测、评测与 GGUF/ONNX 导出，并附本地 Web UI。核心机制 layer streaming 将冻结基座留在内存、逐层送入 GPU，使 8B 模型可在 4 GB 笔记本显卡上训练（官方标注 BETA）。支持 HuggingFace Hub 任意因果语言模型，提供 PyPI/pipx/Docker 安装与 Colab 验证示例；训练需 [train] extra，CPU 训练仅用于测试且被标注为实验性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单 YAML 配置完成 init/train/chat/push/merge/export 工作流
- layer streaming（stream_layers: true，BETA）使 4 GB GPU 可训练 8B 模型
- 导出 GGUF/ONNX/TensorRT，兼容 Ollama、llama.cpp 等部署目标
- 支持 SFT/DPO/GRPO/PPO/KTO/ORPO 等多任务与 Alpaca/ShareGPT/ChatML 等数据格式自动检测

## 适用场景

- 在低显存笔记本 GPU 上对开源模型做 LoRA/QLoRA 微调
- 从配置模板起步完成训练到导出的完整流程并推送到 Hub
- 训练本地私有数据的领域模型后导出为 GGUF 部署

## 场景标签

`微调` `模型量化` `强化学习` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L40: Soup turns the pain of LLM fine-tuning into a simple workflow. One config, one command, done.
> L48: **Fine-tune an 8B model on a 4 GB laptop GPU.** Layer streaming keeps the frozen base out of
> L224: Soup works with **any** text-generation model on the

## 星数曲线

```mermaid
xychart-beta
    title "MakazhanAlpamys/Soup 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 10744 --> 11422
    line [10800, 10833, 10909, 10955, 10986, 11012, 11039, 11049, 11060, 11072, 11081, 11139, 11175, 11179, 11187, 11191, 11201, 11210, 11234, 11276, 11287, 11304, 11323, 11340, 11351, 11357, 11366]
```

2026-11-27 10,800 → 2026-12-26 11,366（+566）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `de8b41b898ee` · [字段定义](../../DATASET.md)*
