# sgyaqing/verdict

⭐ 13 · Rust · Apache-2.0 · 推送 2026-11-10 · [GitHub](https://github.com/sgyaqing/verdict) · 个人维护 · 中文 README

**System One 决策模型的高性能推理服务引擎**

面向 System One 决策模型的推理服务引擎：提供五类 Verdict-ready 模型包的一键服务、变体家族选择、以及 laya/von 家族检查点的一次性转换工具。暴露 /v1/systemone、/v1/decisions、单问题端点及 OpenAI 兼容层等 API，支持文本、图像与视频输入（依模型能力），附带 /health、Prometheus /metrics 与 CUDA graph 覆盖报告。通过 Docker 或 verdict serve 命令运行，模型可从 Hugging Face 或 ModelScope 获取。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五类决策模型包的 verdict serve 一键服务与 :variant 变体选择
- verdict convert/download 将 laya、von 家族检查点转为可服务包
- 同时提供 SystemOne 原生 API 与 OpenAI Decisions 协议及 chat/completions 兼容层
- Prometheus 指标、/health 健康检查与 CUDA graph 覆盖报告

## 适用场景

- 为决策模型（选择/评分/断言核验）搭建高吞吐推理服务
- 用 OpenAI SDK 指向本地端点调用决策类接口
- 将微调后的 laya/von 检查点转换为可部署的服务包

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: Verdict is a high-performance serving engine for System One decision models.
> L139: The System One category's native API, defined by Jev and implemented by Laya's runtime, Ollama, LiteLLM, and more.
> L247: `GET /health` answers `{"status":"ok","version":"0.4.0"}` once every engine replica is serving, and a 503 with `{"

## 星数曲线

```mermaid
xychart-beta
    title "sgyaqing/verdict 星数(近 2 点)"
    x-axis ["2026-12-02", "2027-01-01"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-02 13 → 2027-01-01 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `514203eb511a` · [字段定义](../../DATASET.md)*
