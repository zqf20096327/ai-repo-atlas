# ArtificialAnalysis/aa-agentperf-local

⭐ 150 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/ArtificialAnalysis/aa-agentperf-local) · [官网](https://artificialanalysis.ai) · 组织维护

**基准测试本机为 AI agent 提供 LLM 推理的速度**

由 Artificial Analysis 开源的本地 LLM 推理基准工具：将录制的 agent 对话（每轮携带完整上下文）回放到 OpenAI 兼容模型服务器，报告吞吐与延迟（tokens/s、首 token 与回合 p95/中位值），只测速度不测输出质量。支持回测已运行的服务器，或由 managed-run 下载经 SHA-256 校验的固定版本模型并启动服务；提供 TUI 与 CLI，工具调用时间可用 Docker 容器实跑。限制：完整回放需 65,536 token 上下文；ignore_eos/min_tokens 非 OpenAI API 标准参数，Ollama 不支持并以 recorded 策略降级运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 回放真实 agent 轨迹（默认 8 任务 168 轮）测量吞吐与延迟
- managed-run 自动下载并校验固定版本模型、启动服务、运行回放
- 可选 Rust 客户端，与 Python 客户端输出相同指标
- tool-mode live 在 Docker 容器中实跑录制命令计入真实工具时间

## 适用场景

- 对比本机不同推理框架服务 agent 工作负载的吞吐与延迟
- 验证设备能否承载 65k 上下文的 agent 回放，或用 8k 小回放做安装检查
- 将本地基准结果构建提交文件上传至 Artificial Analysis

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L15: `agentperf-local` measures how fast your machine serves an AI agent. It replays
> L16: recorded agent conversations against an OpenAI-compatible model server and
> L10:  An open-source tool from Artificial Analysis.

## 星数曲线

```mermaid
xychart-beta
    title "ArtificialAnalysis/aa-agentperf-local 星数(近 13 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-27"]
    y-axis "stars" 133 --> 151
    line [134, 135, 136, 138, 141, 142, 144, 145, 147, 148, 149, 150, 150]
```

2026-11-28 134 → 2026-12-27 150（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `47767f040346` · [字段定义](../../DATASET.md)*
