# stdlogits/neuron-lens.com

⭐ 26 · TypeScript · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/stdlogits/neuron-lens.com) · [官网](https://neuron-lens.com) · 个人维护

**为研究者提供开源 LLM 神经元与注意力头的响应解释浏览站**

可视化网站 neuron-lens.com，展示 Qwen3、Qwen3.5、Gemma 4、OLMo 3、Pythia 等开源语言模型中每个 MLP 神经元与注意力头对哪些词语激活、激活最强的示例，以及施加推动会促使模型说什么。每个单元有可寻址的 URL，分析结果来自 weight lenses、top firings 与 steering checks，标签由 Claude Haiku 5.5 生成。站点为 Vite + Svelte 5 静态单页应用，读取托管在 Cloudflare R2 上的数 GB 预构建 JSON 目录；同时向 AI agent 提供 MCP 服务器与 /llms.txt，含 list_models、search_units 等四个工具，无需登录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 为多个开源模型系列的每个神经元与注意力头提供激活触发词、最强触发示例与 steering 结果
- 每个单元有地址化 URL（如 /qwen3-8b/L8/n344），并输出无脚本可读的纯 HTML
- 向 AI agent 提供 MCP 服务器（四个工具，免登录）与 /llms.txt
- 附带研究使用指南 Guide

## 适用场景

- 在可解释性研究中查找特定神经元/注意力头响应的内容
- 通过单元地址页分享分析结果给他人
- 让 AI agent 通过 MCP 工具检索模型单元数据

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: neuron-lens.com shows what each neuron and attention head inside open
> L14: The readings come from the neuron-lens analysis (weight lenses, top firings, steering checks), with
> L17: For people: the Guide shows how to use it in research. For AI agents:

## 星数曲线

```mermaid
xychart-beta
    title "stdlogits/neuron-lens.com 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-25"]
    y-axis "stars" 25 --> 28
    line [27, 26, 26]
```

2026-11-26 27 → 2026-12-25 26（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `f7a6f4171a72` · [字段定义](../../DATASET.md)*
