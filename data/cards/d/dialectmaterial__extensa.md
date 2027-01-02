# dialectmaterial/extensa

⭐ 447 · C++ · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/dialectmaterial/extensa) · [官网](https://extensa.run) · 个人维护 · 中文 README

**面向 8–32 GB GPU 的本地 LLM 推理引擎与编码栈**

Extensa 由三部分组成：原生 C++/CUDA 推理引擎（直接加载 Hugging Face safetensors，无需转换，对外提供 OpenAI/Anthropic/Gemini 兼容 API）、45 MiB 编码 LoRA 适配器，以及量化感知的投机解码 drafter。通过 install.sh 安装预编译 Linux/Windows 二进制或从源码构建，支持连续批处理、LoRA 热切换，并用 extensa setup 自动配置 Claude Code、Aider、Codex CLI 等编码代理接入本地端点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 原生 C++/CUDA 引擎直接读取 Hugging Face safetensors 权重，无需转换
- 对外提供 OpenAI、Anthropic、Gemini 兼容 API 端点
- 45 MiB 编码 LoRA 与投机 drafter 配合，LoRA 支持亚 9 ms 热切换
- extensa setup 一键配置 pi/claude-code/codex/opencode/aider 等代理接入

## 适用场景

- 在 8 GB 显存的笔记本 GPU 上本地运行 35B 级 MoE 模型做代码编辑
- 为本地编码代理提供 OpenAI/Anthropic 兼容的推理端点
- 在 RTX 5090 上并行 32 路流做批量代码生成

## 场景标签

`代码生成` `推理引擎` · 领域:编码与开发

## 证据(README 行号)

> L18: **Extensa** is a local AI coding stack for **Qwen4-35B-A3B** and **Mistral 5 / NemoChonk-Nano-95B-A7B**: native C++
> L22: - **01 · Extensa Engine:** Native C++/CUDA runtime that loads raw Hugging Face weights directly with no conversion.
> L39: Serves on `http://127.0.0.1:8087` (`qwen4-35b-a3b`) one request at a time by default; pass `--max-concurrency 32` (

## 星数曲线

```mermaid
xychart-beta
    title "dialectmaterial/extensa 星数(近 24 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 481
    line [16, 136, 188, 199, 206, 213, 223, 227, 231, 234, 240, 245, 246, 249, 251, 297, 344, 354, 362, 374, 418, 427, 439, 439]
```

2026-12-07 16 → 2027-01-02 439（+423）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `7d074a4a932e` · [字段定义](../../DATASET.md)*
