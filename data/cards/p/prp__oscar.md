# prp/oscar

⭐ 29 · Rust · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/prp/oscar) · 个人维护

**Apple Silicon 上运行超内存 MoE 大模型的弹性本地推理服务**

用 Rust 编写的 LLM offloading 服务，在 Mac 统一内存上弹性调度：像 OS 页缓存一样借用空闲内存并按需归还，结合路由感知的专家预取与 GPU 空闲算力上的自草稿机制，运行大于物理内存的量化开源 MoE 模型。提供 OpenAI 兼容 API 服务器、终端聊天、菜单栏应用与命令行工具，模型从 Hugging Face 下载并本地重量化。要求 Apple Silicon（M1–M5）与 macOS 27 及以上，发行版未经 Apple 公证需手动放行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 弹性内存管理：借用空闲内存并在压力下归还，可运行最高 9 倍于内存的模型
- OpenAI 兼容 API 服务器（端口 11434），支持流式输出、工具调用与推理输出
- 自定义 Metal GPU 内核直接在量化权重上计算（1-bit 至 8-bit）
- 菜单栏应用选择/下载/移除模型，数据完全本地不出机器

## 适用场景

- 在内存有限的 MacBook 上本地运行大型 MoE 开源模型
- 为本地开发提供 OpenAI 兼容的推理 API 端点
- 配合 OpenCode 等编码客户端做本地 agentic coding
- 监控模型服务的内存占用与 token 速率日志

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: Oscar is an elastic LLM offloading service for Apple Silicon machines, written in Rust, that runs mixture-of-experts
> L26: - 🔌 **OpenAI-compatible API server** with streaming chat completions, tool calling and reasoning output
> L145: |`oscar serve --model <MODEL>`|Serves a model as an OpenAI-compatible server on port 11434|

## 星数曲线

```mermaid
xychart-beta
    title "prp/oscar 星数(近 10 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-15", "2026-12-19"]
    y-axis "stars" 3 --> 31
    line [5, 17, 20, 21, 25, 26, 27, 28, 29, 29]
```

2026-11-21 5 → 2026-12-19 29（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `bce5510a7072` · [字段定义](../../DATASET.md)*
