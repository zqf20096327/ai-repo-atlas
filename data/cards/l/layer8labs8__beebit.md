# layer8labs8/beebit

⭐ 34 · Rust · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/layer8labs8/beebit) · 个人维护

**单文件零依赖的 Rust GGUF 本地 LLM 推理引擎**

BeeBit 是一个纯 Rust 编写的单文件（约 2.6 MB、0 外部 crate）GGUF 推理引擎，在普通 CPU 上运行 0.6B 至 35B MoE 模型，支持 1.58-bit 到 8-bit 量化格式原位加载。提供桌面应用（beebit app）、终端 TUI、CLI、OpenAI 兼容 HTTP API、MCP Server 与 C 动态库六种接口。内存不足时可将 MoE 专家权重留在磁盘按需读取；内置经 SHA-256 校验的模型目录与 HuggingFace GGUF 仓库拉取，支持二维码手机浏览器聊天、CPU/GPU（OpenCL）切换与笔记本温控模式。不支持视觉模型、分片 GGUF 等格式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单文件约 2.6 MB，0 外部 crate，无运行时安装
- 支持 OpenAI 兼容 HTTP API、MCP Server、TUI、桌面应用与 C DLL
- MoE 权重磁盘按需读取，16 GB 内存机器可跑 30B 模型
- 内置 SHA-256 校验模型目录并可浏览 HuggingFace GGUF 仓库

## 适用场景

- 在无 GPU 的普通电脑上离线运行本地大模型
- 通过 OpenAI 兼容 API 或 MCP 把本地模型接入其他工具
- 用 USB 便携模式携带单文件引擎与模型随处运行
- 笔记本上通过温控模式长时间推理

## 场景标签

`推理引擎` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5: **A single-file (~2.6 MB), zero-dependency GGUF LLM inference engine in pure Rust.**
> L7: Run local LLMs on a plain CPU, from 0.6B up to 35B mixture-of-experts models, 1.58-bit to 8-bit, with a built-in **D

## 星数曲线

```mermaid
xychart-beta
    title "layer8labs8/beebit 星数(近 8 点)"
    x-axis ["2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 4 --> 36
    line [6, 13, 26, 28, 29, 31, 32, 34]
```

2026-12-18 6 → 2026-12-26 34（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `8bd208ef1b0b` · [字段定义](../../DATASET.md)*
