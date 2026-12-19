# Burakkylmz/llm-sampling-lab

⭐ 25 · Python · 推送 2026-12-01 · [GitHub](https://github.com/Burakkylmz/llm-sampling-lab) · 个人维护

**LLM 采样策略实验平台：理解 Temperature/Top-k/Top-p 的影响**

Python 项目，用于研究 Temperature、Top-p（核采样）与 Top-k 如何影响概率分布与文本生成。结合真实模型实验（Groq/OpenAI/Ollama）、离线 token 采样模拟器和 Streamlit 仪表盘，支持交互式实验、延迟/token 统计、跨实验基准对比、Bootstrap 置信区间与 JSON/CSV/PNG 报告导出。默认通过 Docker Compose 运行，无需主机安装 Python；离线模拟不依赖 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 离线采样模拟器无需 API key，基于固定概率分布复现采样过程
- 真实实验支持 Groq、OpenAI、Ollama 三种后端（原生 Top-k 仅 Ollama）
- Streamlit 仪表盘含实验、结果、分析、历史、对比、性能、受控基准七个标签页
- 受控基准提供 P50/P90/P95/P99 分位数、标准差、Bootstrap 区间与离群点诊断

## 适用场景

- 想通过可复现模拟理解 Temperature/Top-k/Top-p 对分布的影响
- 用 Groq 或本地 Ollama 模型做采样参数的对比实验
- 测量并对比不同实验运行的延迟与 token 消耗

## 场景标签

`模型评测` `教程课程` · 领域:评测与运维

## 证据(README 行号)

> L5: LLM Sampling Lab is a Python project for investigating how **Temperature**, **Top-p (nucleus sampling)** and **Top-k
> L18: **Requirements:** Git and Docker Desktop (Windows/macOS) or Docker Engine with Docker Compose (Linux). Python and u
> L94: The dashboard includes **Experiment**, **Results**, **Analytics**, **History**, **Comparison**, **Performance**, an

## 星数曲线

```mermaid
xychart-beta
    title "Burakkylmz/llm-sampling-lab 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-11-23", "2026-12-04", "2026-12-19"]
    y-axis "stars" 22 --> 26
    line [23, 24, 25, 25]
```

2026-11-20 23 → 2026-12-19 25（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `1b4ffdde29f2` · [字段定义](../../DATASET.md)*
