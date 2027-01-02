# layer8labs8/beebit

⭐ 46 · Rust · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/layer8labs8/beebit) · 个人维护

**单文件纯 Rust 的本地 GGUF 大模型推理引擎**

约 3.3MB、零外部 crate 的单文件 LLM 推理引擎，支持 1-bit 到 8-bit GGUF 原生运行与 BitNet 1.58-bit；提供桌面应用、TUI、命令行、OpenAI 兼容 HTTP API（端口 11434）、MCP server 与 C DLL 多种使用方式。MoE 模型权重超出内存时从磁盘读取；0.9.7 起支持 OpenCL GPU（可选）与多卡分片。README 同时给出 CPU/GPU 下的 tokens/s 基准表，并说明大稠密模型在 CPU 上慢、仅支持文本等限制。适合需要在本地/离线运行模型并对接其他工具的用户。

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

- 单文件约 3.3MB，纯 Rust、0 外部 crate 依赖
- 提供桌面应用、TUI、CLI、OpenAI 兼容 HTTP API、MCP server、C 库多种接口
- 支持 1-bit 至 8-bit GGUF 原生量化与 BitNet b1.58
- 内存不足时从磁盘读取模型缺失部分；可选 OpenCL GPU 支持

## 适用场景

- 在无显卡或内存有限的电脑上本地运行大模型
- 通过 OpenAI 兼容 API 把本地模型接入已有工具链
- 把本地模型作为 MCP server 接入 Claude、Cursor、VS Code
- 手机扫码连接电脑上的模型进行对话

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L37: - **Your choice of interface.** Desktop app, terminal, command line, HTTP API, MCP server and C library.
> L159: `beebit serve` offers an OpenAI-compatible API, so most tools only need a new address:
> L170: - MCP server for Claude, Cursor, VS Code and others

## 星数曲线

```mermaid
xychart-beta
    title "layer8labs8/beebit 星数(近 13 点)"
    x-axis ["2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 50
    line [6, 13, 26, 28, 29, 31, 32, 34, 39, 40, 42, 46, 46]
```

2026-12-18 6 → 2027-01-02 46（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `ea1255f9b2fc` · [字段定义](../../DATASET.md)*
