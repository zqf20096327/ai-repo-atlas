# ArtificialAnalysis/aa-agentperf-local

⭐ 141 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/ArtificialAnalysis/aa-agentperf-local) · [官网](https://artificialanalysis.ai) · 组织维护

**给本地 LLM 服务做 agent 轨迹回放性能基准测试的工具**

命令行工具：将录制的 agent 会话回放到 OpenAI 兼容模型服务器，报告吞吐量与延迟，每轮请求携带完整上下文以模拟真实 agent 负载，仅测速度不测输出质量。支持两种模式：对已运行的服务器做 attached 基准，或由工具下载固定版本模型并启动服务器（managed-run）。提供 TUI 交互界面、可选 Docker 内真实工具调用回放、可选 Rust 客户端，以及结果提交功能。仅测速度不测输出质量。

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

- 回放 8 个录制 agent 任务、168 轮的默认基准（agentperf-default-v1），exact 策略保证可比较性
- managed-run 下载固定版本模型并校验 SHA-256 后自动启停服务器
- live 工具模式在 Docker 容器内运行录制的 shell 命令以还原真实工具耗时
- 支持 llama.cpp/vLLM/SGLang/Splash/oMLX 等本地推理框架的托管运行

## 适用场景

- 测我的机器跑某个本地模型给 agent 用时每秒能吐多少 token
- 在更新模型服务器版本前后对比延迟与吞吐变化
- 用录制下来的真实 agent 工作负载而非合成短请求做压测

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L9:  Benchmark how fast your machine serves an AI agent.
> L15: `agentperf-local` measures how fast your machine serves an AI agent. It replays
> L36: `agentperf-local deployment-options --profile-id <id>` shows which frameworks

## 星数曲线

```mermaid
xychart-beta
    title "ArtificialAnalysis/aa-agentperf-local 星数(近 12 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07"]
    y-axis "stars" 105 --> 144
    line [108, 129, 132, 133, 134, 133, 134, 135, 136, 138, 141, 141]
```

2026-11-07 108 → 2026-12-07 141（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `7153efcd298d` · [字段定义](../../DATASET.md)*
