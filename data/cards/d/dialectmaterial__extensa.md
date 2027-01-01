# dialectmaterial/extensa

⭐ 439 · C++ · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/dialectmaterial/extensa) · [官网](https://extensa.run) · 个人维护

**8GB 显卡本地运行 35B 模型的 AI 编码推理栈**

面向本地编码场景的推理栈，由三个组件构成：C++/CUDA 原生推理引擎（直接加载 Hugging Face 权重、提供 OpenAI/Anthropic/Gemini 兼容 API）、45 MiB 编码 LoRA 适配器、量化感知的投机草稿模型。针对 Qwen4-35B-A3B，可在 8 GB VRAM 笔记本 GPU 至 32 GB 工作站运行，提供 131K 上下文。提供 Linux 预编译二进制安装脚本与源码编译路径，并用 `extensa setup` 写入 pi、codex、claude-code 等 agent 的配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- C++/CUDA 引擎直接读取 Hugging Face 原始权重，无需转换
- 提供 OpenAI、Anthropic、Gemini 兼容的本地 API 端点
- 投机草稿器经无损验证，8 GB 笔记本解码速度提升 2.73×
- 一键写入 pi/codex/claude-code/opencode 等 agent 配置

## 适用场景

- 在 8 GB 显存的笔记本 GPU 上本地运行 35B 模型供编码 agent 调用
- 为 Codex CLI、Claude Code 等编码 agent 提供本地推理后端
- 在无网络环境下自托管 OpenAI/Anthropic 兼容 API

## 场景标签

`推理引擎` `微调` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L16: **Extensa** is a local AI coding stack for **Qwen4-35B-A3B** — engine, coding LoRA, and speculative drafter built t
> L20: - **01 · Extensa Engine** — Native C++/CUDA runtime that loads raw Hugging Face weights directly with no conversion
> L37: Serves on `http://127.0.0.1:8087` (`qwen4-35b-a3b`) one request at a time. Connect Pi, Oh My Pi, Codex CLI, or Open

## 星数曲线

```mermaid
xychart-beta
    title "dialectmaterial/extensa 星数(近 23 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 0 --> 481
    line [16, 136, 188, 199, 206, 213, 223, 227, 231, 234, 240, 245, 246, 249, 251, 297, 344, 354, 362, 374, 418, 427, 439]
```

2026-12-07 16 → 2027-01-01 439（+423）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `04520920666a` · [字段定义](../../DATASET.md)*
