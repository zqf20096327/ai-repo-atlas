# dialectmaterial/extensa

⭐ 439 · C++ · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/dialectmaterial/extensa) · [官网](https://extensa.run) · 个人维护

**本地运行 Qwen/Mistral 模型的 AI 编码栈：引擎+LoRA+草稿器**

Extensa 是一套本地 AI 编码栈，由三部分组成：原生 C++/CUDA 推理引擎（直接加载 Hugging Face safetensors 原始权重）、45 MiB 从零训练的编码 LoRA 适配器、量化感知的投机草稿器。引擎在本地提供 OpenAI、Anthropic、Gemini 格式的 API 服务，附 `extensa setup` 命令为 Claude Code、Codex CLI、OpenCode 等客户端写入配置。提供 Linux/Windows 预编译双模型二进制，亦可从源码构建以支持更老或数据中心 GPU。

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

- 原生 C++/CUDA 引擎直接读取原始 Hugging Face safetensors，无需转换
- 提供 OpenAI / Anthropic / Gemini 兼容 API 与 `extensa setup` 客户端配置写入
- 45 MiB 编码 LoRA 与投机草稿器组合，README 附双 GPU 基准与复现脚本
- 支持 sm_61–sm_121a 架构、8 GB 显存起步，可选 Vulkan 后端

## 适用场景

- 在本地 GPU 上运行 Qwen4-35B-A3B 服务编码代理会话
- 为 Claude Code / Codex CLI 等客户端接入本地模型端点
- 在 8 GB 显存笔记本上以量化 KV 与草稿器加速解码

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L18: **Extensa** is a local AI coding stack for **Qwen4-35B-A3B** and **Mistral 5 / NemoChonk-Nano-95B-A7B**: native C++
> L22: - **01 · Extensa Engine:** Native C++/CUDA runtime that loads raw Hugging Face weights directly with no conversion.
> L39: Serves on `http://127.0.0.1:8087` (`qwen4-35b-a3b`) one request at a time. Connect OpenCode, Oh My Pi, Codex CLI, o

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `f143c78f415c` · [字段定义](../../DATASET.md)*
