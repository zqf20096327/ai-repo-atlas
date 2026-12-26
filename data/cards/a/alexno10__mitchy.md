# alexno10/mitchy

⭐ 3 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/alexno10/mitchy) · [官网](https://mitchy.qoderman.workers.dev) · 个人维护

**本地 AI 模型兼容性检查站：按你的硬件匹配可运行的模型**

一个网站加可选扫描工具：用户选择显卡或 Mac 型号（或让站点自动检测），浏览器内即时计算哪些开源权重模型能在本地运行、回复速度如何，并给出启动离线对话的命令。模型目录每 6 小时从 Hugging Face 自动同步 50 个最新开源权重模型；支持按质量、聊天长度和应用（Ollama/llama.cpp/MLX/vLLM）等选项筛选。无注册、无追踪、计算在浏览器端完成。架构为 Astro+React 前端、Cloudflare Worker API、独立的内存与速度估算引擎包。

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

- 按硬件（显卡/Mac 型号）即时匹配可运行模型与预估速度
- 每 6 小时自动从 Hugging Face 同步新模型
- 计算在浏览器本地完成，无注册与数据收集
- 可选的零 PII 硬件扫描脚本与 CLI

## 适用场景

- 换模型前先确认自己的显存能跑哪些本地模型
- 为不同运行时（Ollama/llama.cpp 等）获取对应的启动命令
- 跟踪开源权重模型新发布并评估适配性

## 场景标签

 · 领域:本地 LLM 基础设施/模型选型工具

## 证据(README 行号)

> L12: Open **mitchy**, pick your graphics card or Mac (or let the site detect it for you), and immediately see which mode
> L18: - **Simple by Default, Detailed When Needed:** Choose easy options like quality (`Smaller`, `Balanced`, `Higher Qua

## 星数曲线

```mermaid
xychart-beta
    title "alexno10/mitchy 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-25 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `757a5de66f1d` · [字段定义](../../DATASET.md)*
