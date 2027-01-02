# PythonicNinja/ColabLLM

⭐ 14 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/PythonicNinja/ColabLLM) · 个人维护

**在 Google Colab GPU/TPU 上运行开源 LLM 并暴露本地 OpenAI 兼容 API**

本地运行的工作台应用：连接用户的 Google Colab 账户后，按 46 个预置 recipe 在 8 个 GPU/TPU 档位上启动虚拟机，以内置引擎（exl3、vllm、sglang、llamacpp 等）运行开源权重模型，并通过固定本地端点 `http://127.0.0.1:3020/v1` 暴露 OpenAI 兼容 API。提供 Pareto 前沿图表选型、多策略 VM 请求（Parallel Race/Priority Waterfall）、热切换与磁盘清理、实时遥测与 SSE 日志、14 主题与 8 语言界面。使用时按 Colab 计费单元向 Google 付费，软件本身 MIT 许可、免费。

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

- 固定本地 OpenAI 兼容端点，支持 /v1/chat/completions 与 /v1/responses
- Pareto 前沿图表按智能/成本/解码速度筛选 46 个 GPU 与 TPU recipe
- 多策略 VM 请求：Parallel Race 与 Priority Waterfall，含 0–1000 次重试
- 一键将 provider 配置写入 pi / omp 客户端

## 适用场景

- 用 Colab 算力在本机运行开源大模型并接入任意 OpenAI 兼容客户端
- 在 GPU/TPU 资源紧张时自动竞争申请 Colab 虚拟机
- 在运行的 VM 上不重建实例地切换模型或刷新磁盘缓存

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: Run frontier open-weight LLMs (**Qwen4**, **Qwen3.8**, **Qwen3.5**, **Qwen3**, **Gemma 4**, **Nemotron 3.5**, **GLM-
> L44: 3. Once status shows **Ready**, chat in the left pane or point your tools at `http://127.0.0.1:3020/v1`.
> L63: 6. **8 Colab GPU & TPU tiers · 46 pinned recipes (12/2026)** — supports **T4-16G**, **L4-24G**, **A100-40G**, **A10

## 星数曲线

```mermaid
xychart-beta
    title "PythonicNinja/ColabLLM 星数(近 5 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-13", "2026-12-16", "2027-01-02"]
    y-axis "stars" 6 --> 15
    line [7, 11, 12, 14, 14]
```

2026-12-09 7 → 2027-01-02 14（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `3419b88ff6e1` · [字段定义](../../DATASET.md)*
