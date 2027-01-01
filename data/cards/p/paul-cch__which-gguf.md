# paul-cch/which-gguf

⭐ 4 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/paul-cch/which-gguf) · [官网](https://huggingface.co/spaces/paulccg/which-gguf) · 个人维护

**按内存预算选 GGUF 模型的计算器，含 CLI 与 MCP**

面向本地运行 LLM 的用户，在下载前判断模型能否放入 RAM/VRAM：按内存预算、上下文长度、KV cache 类型计算规划内存占用，覆盖 2,185 个预计算 llama.cpp 构建与 23,926 个文件元数据，也可粘贴 Hugging Face GGUF 链接仅读取头部离线估算。提供 HF CLI 扩展、浏览器计算器、DuckDB 数据表、离线 .pyz 与 MCP server/agent skill，输出含 pin 版本的下载与运行命令。估算为 buffer 计划值而非峰值 RSS，需自行留余量。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 2,185 个预计算构建（CPU、Apple M3、GPU/RAM 拆分），含 KV cache 量化对比
- 粘贴 Hugging Face URL 仅读 GGUF 头部（几 MB）替代下载数 GB 权重
- 提供 CLI 扩展、离线 Python picker 与 MCP server/agent skill
- 索引不含权重，直接链接上游 Hugging Face revision 并打印 pin 命令

## 适用场景

- 在 16 GiB 笔记本上挑选 128K 上下文可运行的量化模型
- 比较不同 KV cache 格式下的内存占用
- 离线浏览 51 张表与 DuckDB SQL 检索构建数据

## 场景标签

 · 领域:LLM 本地部署/工具

## 证据(README 行号)

> L3: **Check whether a local LLM will fit your RAM or VRAM *before* you download it.** Pick your memory budget, context l
> L33: - **2,185 builds** across 115 models with precomputed `llama.cpp` allocation plans (CPU, Apple M3, and GPU/RAM spli
> L42: - **Data & offline bundles:** Browse 51 tables + DuckDB SQL · Hugging Face Parquet dataset · Offline Python picker 

## 星数曲线

```mermaid
xychart-beta
    title "paul-cch/which-gguf 星数(近 3 点)"
    x-axis ["2026-12-27", "2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-27 3 → 2027-01-01 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `7b813f9dcd53` · [字段定义](../../DATASET.md)*
