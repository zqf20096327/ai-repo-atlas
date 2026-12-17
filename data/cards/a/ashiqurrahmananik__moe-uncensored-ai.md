# ashiqurrahmananik/moe-uncensored-ai

⭐ 4 · C · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/ashiqurrahmananik/moe-uncensored-ai) · [官网](https://moe-uncensored-ai.vercel.app/) · 个人维护

**在低配 PC 本地运行无审查编程模型并提供 API 与终端 Agent**

该项目从 Hugging Face 目录挑选经 abliteration 处理的 MoE 编程模型（Qwen3-Coder、DeepSeek V4 Flash、GLM-5.3-Flash，GGUF 量化），按本机 RAM 与磁盘规划模型选择与专家分层加载（RAM 常驻 + NVMe 流式读取），通过本地 OpenAI 与 Anthropic 兼容 API 提供服务，并内置 Claude-Code 形态的终端编程 Agent（6 个文件/命令工具、diff 确认、/undo 回退）。面向 16 GB RAM、无可用 CUDA 显卡的小型 PC；提供 moe check/compare/smoke 在本机实测速度，目录外任意 Hugging Face 仓库可用 --hf 拉取。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地提供 OpenAI 与 Anthropic 两种兼容 API（:8000）与聊天 UI（:8790）
- 按 RAM/磁盘规划 MoE 专家加载：常驻 + NVMe 流式读取
- 终端编程 Agent：6 个工具、路径沙箱、diff/y-n-a 确认、/undo
- moe check/compare/smoke 在用户机器上实测速度并匹配模型

## 适用场景

- 在 16 GB 内存无 GPU 的 PC 上本地运行 30B 级编程模型
- 把 Aider、Continue、Claude Code 等现有工具指向本地无审查模型
- 让终端 Agent 在工作区内读写文件并执行命令完成编码任务
- 下载前先评估哪些模型能装进本机内存或从磁盘流式运行

## 场景标签

`编码 Agent` `推理引擎` · 领域:编码与开发

## 证据(README 行号)

> L6: MoE Uncensored AI picks an abliterated (uncensored) mixture-of-experts coding
> L8: it through the OpenAI and Anthropic APIs, and gives you a terminal coding agent
> L204: The server speaks both APIs, so your existing tools work against the local

## 星数曲线

```mermaid
xychart-beta
    title "ashiqurrahmananik/moe-uncensored-ai 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-17"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-16 4 → 2026-12-17 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `ecdfa31d3966` · [字段定义](../../DATASET.md)*
