# PythonicNinja/ColabLLM

⭐ 14 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/PythonicNinja/ColabLLM) · 个人维护

**把 Colab GPU/TPU 上的开源 LLM 暴露为本地 OpenAI 兼容 API**

面向拥有 Google Colab 算力单位的用户，提供工作台：通过 google-colab-cli 申请 Colab GPU/TPU 虚拟机，在远程 VM 上以 vllm、sglang、exl3、llamacpp 等引擎运行开源权重模型，并在本地 127.0.0.1:3020 暴露固定的 OpenAI 兼容端点。关键机制包括多策略 VM 抢占（并行竞速/优先瀑布）、43 个预置配方、配方热切换与磁盘清理、实时遥测与 SSE 日志、空闲 20 分钟自动停机。计费由 Google Colab CU 直接结算，工具本身 MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地固定 OpenAI 兼容端点（/v1/chat/completions 与 /v1/responses）
- 多策略 VM 请求：并行 Race、优先 Waterfall、0–1000 次重试
- 8 级 Colab GPU/TPU 档位、43 个预置配方，支持多引擎
- 交互式 Pareto 启动器（智能/成本/解码速度）与 8 语言 UI

## 适用场景

- 在 Colab 上跑开源大模型并接入本地 OpenAI 客户端
- 用 Codex、Open WebUI、SDK 等任意 OpenAI 兼容工具调用远程 VM
- 自动化抢占稀缺的 Colab GPU/TPU 资源并控制计费

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L1: # ColabLLM — Colab GPU/TPU OpenAI-Compatible LLM Workbench
> L120: While a VM is **Ready**, the local proxy exposes a fixed endpoint (so clients never need to track rotating Cloudfl
> L129: - **Codex / ModelDock / Open WebUI / SDKs**: point any OpenAI-compatible client at `http://127.0.0.1:3020/v1`. Bot

## 星数曲线

```mermaid
xychart-beta
    title "PythonicNinja/ColabLLM 星数(近 5 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-22"]
    y-axis "stars" 6 --> 15
    line [7, 11, 12, 14, 14]
```

2026-12-09 7 → 2026-12-22 14（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `718ba34f5792` · [字段定义](../../DATASET.md)*
