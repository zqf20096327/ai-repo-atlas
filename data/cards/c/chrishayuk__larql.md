# chrishayuk/larql

⭐ 1,198 · Rust · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/chrishayuk/larql) · [官网](https://vindex3.org) · 个人维护

**Rust 模型运行时：运行、服务、查询并编辑模型权重**

用 Rust 编写的模型运行时，基于 VINDEX3 模型格式（可执行且可检查）。从 Hugging Face 拉取模型后可运行推理、交互对话、以 OpenAI 兼容 API 对外服务；通过 LQL 查询语言查询模型内部状态，observe 记录各层贡献，支持以 .vlp 补丁形式修改权重并导出为 GGUF；提供 Python 绑定与 NumPy 导出。面向模型研究者与开发者，用于推理服务、机制可解释性实验与模型编辑。安装方式为预编译二进制或源码构建，macOS 用 Metal 后端，Linux/Windows 用 CPU 后端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持从 Hugging Face 拉取模型并转换为 VINDEX3 格式缓存
- 提供 OpenAI 兼容 API 服务端（larql serve）
- LQL 查询语言可查询 logits、记录各层激活（observe/repl）
- 支持 .vlp 权重补丁编辑并可导出 GGUF 给 llama.cpp 或 Ollama

## 适用场景

- 本地命令行运行或对话小型开源模型
- 为应用或 agent 提供 OpenAI 兼容的模型 API
- 做机制可解释性实验：记录注意力与各层贡献
- 对模型权重做补丁编辑并导出到其他运行时

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: LARQL is a model runtime written in Rust. Point it at a Hugging Face model and
> L6: you can chat with it, serve it over an OpenAI-compatible API, ask it questions
> L84: **3. Look inside it.** This is what most runtimes can't do. These commands

## 星数曲线

```mermaid
xychart-beta
    title "chrishayuk/larql 星数(近 13 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 1172 --> 1203
    line [1174, 1175, 1179, 1185, 1193, 1195, 1196, 1198, 1199, 1200, 1201, 1198, 1198]
```

2026-11-08 1,174 → 2026-12-05 1,198（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `241dec5bf979` · [字段定义](../../DATASET.md)*
