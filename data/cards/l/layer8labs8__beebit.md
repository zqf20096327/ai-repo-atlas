# layer8labs8/beebit

⭐ 46 · Rust · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/layer8labs8/beebit) · 个人维护

**个人本地运行 GGUF 模型的单文件 Rust 推理引擎**

单个约 2.7MB 的纯 Rust 可执行文件（0 外部 crate），在本地 CPU 上读取 1–8 位 GGUF 模型并生成文本回复。提供桌面应用、TUI、命令行、OpenAI 兼容 HTTP API（端口 11434）、MCP server、C DLL 六种接口，支持手机扫码访问本机模型；RAM 不足时从磁盘流式读取缺失权重。局限：大 dense 模型在 CPU 上慢、仅支持文本、GPU 路径（OpenCL，可选）未覆盖全部模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单文件约 2.7MB，纯 Rust、0 外部 crate，无需安装即可离线运行
- 支持 Q2_K–Q8_0、IQ1–IQ4 等 GGUF 量化格式及 BitNet b1.58 1-bit 模型
- RAM 不足时从磁盘流式读取权重；Mixture-of-experts 模型 35B 级在 4 CPU 线程上可写 8–11 tokens/s
- 六种接口：桌面应用、TUI、CLI、OpenAI 兼容 HTTP API、MCP server、C 库

## 适用场景

- 在没有 GPU 的笔记本或云主机上本地运行大语言模型
- 把 beebit serve 当作 OpenAI 兼容端点接入现有工具链
- 通过 MCP server 让 Claude、Cursor、VS Code 等调用本地模型
- 断网环境下离线对话

## 场景标签

`推理引擎` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5: **Run AI models on your own computer. No graphics card, nothing to install, works offline.**
> L37: - **Your choice of interface.** Desktop app, terminal, command line, HTTP API, MCP server and C library.
> L142: `beebit serve` offers an OpenAI-compatible API, so most tools only need a new address:

## 星数曲线

```mermaid
xychart-beta
    title "layer8labs8/beebit 星数(近 12 点)"
    x-axis ["2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 50
    line [6, 13, 26, 28, 29, 31, 32, 34, 39, 40, 42, 46]
```

2026-12-18 6 → 2027-01-01 46（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `3c2adf4322ca` · [字段定义](../../DATASET.md)*
