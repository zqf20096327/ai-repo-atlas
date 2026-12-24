# layer8labs8/beebit

⭐ 31 · Rust · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/layer8labs8/beebit) · 个人维护

**给本地跑 GGUF 模型的开发者的单文件 Rust 推理引擎**

单个约 2.6 MB 可执行文件、0 外部 crate 的纯 Rust GGUF 推理引擎，在 CPU 上运行 0.6B 到 35B MoE 模型，支持 1.58-bit 到 8-bit 量化格式。提供桌面应用、TUI、CLI、OpenAI 兼容 HTTP API、MCP Server 与 C 共享库多种接口；内存不足时可将 MoE 专家按需从磁盘读取，附 SHA-256 校验的模型目录与 HuggingFace 仓库浏览。默认上下文 2048 token，CPU-only（另有 OpenCL 卸载开关）。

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

- 单文件约 2.6 MB、零外部依赖的纯 Rust 实现
- 支持 1.58-bit（BitNet）至 8-bit GGUF 量化格式原比特运行
- 提供桌面应用、TUI、OpenAI 兼容 HTTP API、MCP Server、C DLL 五种接口
- RAM 不足时自动将 MoE 专家保留在磁盘按需读取

## 适用场景

- 在没有 GPU 的普通 CPU 笔记本上离线运行本地大模型
- 给本地模型提供 OpenAI 兼容 HTTP API 供程序调用
- 用 MCP Server 把本地模型接入 agent 工作流
- 通过 C DLL 把推理能力嵌入自有程序

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: **A single-file (~2.6 MB), zero-dependency GGUF LLM inference engine in pure Rust.**
> L7: Run local LLMs on a plain CPU, from 0.6B up to 35B mixture-of-experts models, 1.58-bit to 8-bit, with a built-in **D
> L31: |**Interfaces**|**Desktop App** (`beebit app` or double-click the `.exe`), **TUI** (`beebit tui`), **CLI**, **HTTP 

## 星数曲线

```mermaid
xychart-beta
    title "layer8labs8/beebit 星数(近 6 点)"
    x-axis ["2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 4 --> 33
    line [6, 13, 26, 28, 29, 31]
```

2026-12-18 6 → 2026-12-24 31（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `e5f750a733a4` · [字段定义](../../DATASET.md)*
