# dialectmaterial/extensa

⭐ 251 · C++ · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/dialectmaterial/extensa) · 组织维护

**在 8GB 显存 GPU 上以 200+ tok/s 本地运行 35B 模型的推理服务**

C++20/CUDA 编写的本地 LLM 推理引擎，直接读取 Hugging Face safetensors（无需 GGUF 转换），通过三层内存层级将 MoE 专家分配到 VRAM/主机内存/NVMe，支持 DFlash2 无损投机解码与需求分页 KV 缓存。内置服务器提供 OpenAI 与 Anthropic 兼容端点，附带 setup 子命令为 Pi、Claude Code、Codex CLI 等编码 agent 生成配置。Linux 与 Windows 原生构建，无运行时 Python 依赖；README 披露 GPU 基准数据来自单台笔记本。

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

- 三层内存层级：VRAM + 主机 RAM + NVMe io_uring 流式读取专家
- DFlash2 投机解码与弹性 1M 上下文（分页 KV + NVMe 前缀缓存）
- 提供 OpenAI /v1 与 Anthropic /v1/messages 兼容 API，支持流式工具调用与 JSON Schema 约束
- 内置 setup 助手一键接入 Pi/Claude Code/Codex CLI/OpenCode

## 适用场景

- 在 8GB 显存笔记本 GPU 上本地跑编码 agent 的后端模型
- 为 Claude Code/Codex 等工具提供本地推理端点
- 需要长上下文（470K+ token）的本地推理与基准测试

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L10: **Extensa** runs **Qwen4-35B-A3B** (~36 GB of active weights) on an **8 GB laptop GPU** at **200+ tok/s**, straight
> L63: Extensa ships a built-in zero-dependency setup helper for **Pi**, **Oh My Pi (`omp`)**, **Claude Code**, **Codex CL
> L136: - `POST /v1/chat/completions` — OpenAI Chat Completions (SSE streaming, `<think>` separation, `reasoning_effort`, 

## 星数曲线

```mermaid
xychart-beta
    title "dialectmaterial/extensa 星数(近 15 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 0 --> 274
    line [16, 136, 188, 199, 206, 213, 223, 227, 231, 234, 240, 245, 246, 249, 251]
```

2026-12-07 16 → 2026-12-23 251（+235）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `b620b009caf2` · [字段定义](../../DATASET.md)*
