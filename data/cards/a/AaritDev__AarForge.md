# AaritDev/AarForge

⭐ 3 · Shell · GPL-3.0 · 推送 2026-12-12 · [GitHub](https://github.com/AaritDev/AarForge) · 组织维护

**本地 LLM 微调流水线：对话 JSONL 训出可跑 Ollama 的 GGUF**

AarForge 是一条本地 LLM 微调与部署流水线，输入 OpenAI 风格的对话 JSONL 数据集（system/user/assistant 消息），基于 Unsloth、LoRA 与 4-bit 量化在消费级 GPU 上训练轻量适配器，再合并导出为 GGUF 格式，并生成 Ollama Modelfile 部署到本地 Ollama。提供 Linux 与 Windows 11 的交互式安装脚本与向导式训练 CLI，管理运行产物与日志。Ollama 为可选项，训练与导出可在无 Ollama 时完成；GGUF 导出需要 git、CMake、C++ 编译器等工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Unsloth + LoRA + 4-bit 量化降低 GPU 显存需求（约 6 GB VRAM 起）
- 读取 OpenAI 风格对话 JSONL，自动校验消息格式规则
- 训练后合并导出 GGUF，生成 Ollama Modelfile 并部署本地模型
- 提供 Linux/Windows 交互式安装器与训练向导 CLI

## 适用场景

- 在自己的消费级 GPU 上微调一个专属模型并本地运行
- 把对话式客服/助手数据集转成可部署的 GGUF 模型
- 不想搭建云端训练环境，本地完成微调全流程

## 场景标签

`微调` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L23: AarForge is an opinionated local LLM fine-tuning and deployment pipeline that transforms conversational JSONL datas
> L25: Built around Unsloth, LoRA, 4-bit quantization, and Hugging Face tools, AarForge makes local LLM fine-tuning more a

## 星数曲线

```mermaid
xychart-beta
    title "AaritDev/AarForge 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-20"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-14 3 → 2026-12-20 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `929ebe674676` · [字段定义](../../DATASET.md)*
