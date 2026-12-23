# mit-han-lab/EvolvingInfra

⭐ 466 · Python · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/mit-han-lab/EvolvingInfra) · [官网](https://inference-rsi.com/) · 组织维护

**为 agent 工作负载自适应的 LLM 推理服务框架**

Evolving Infra 是一个面向 agent 工作负载的 LLM serving 系统：通过解耦 prefill/decode 计算分配与共享 KV cache 管理、在线 cost model 预测负载、agent 感知的分布式 KV 管理三项设计，纯在线自适应而无需离线 profiling。仓库采用 agent-native 形式，部署、连接 agent、复现论文基准均由编码 agent 按 skill 执行；提供 Docker 运行时镜像（x86_64 与 aarch64），引擎仅限定 DeepSeek-V4.x 与 GLM-5.x 模型，硬件面向 GB300/H200/B300 等 GPU 集群。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯在线自适应，无离线 profiling，节点秒级切换 prefill/decode 且无需重启
- agent 感知的分布式 KV 管理器，按 agent 分支保留/驱逐 KV
- 部署、连接 harness、复现论文、诊断运行均以编码 agent skill 形式提供
- 提供 Docker 运行时镜像与 Python Agent SDK

## 适用场景

- 在 GPU 集群上为 coding/math/computer-use agent 提供 LLM 推理服务
- 用编码 agent 按技能逐步部署服务栈并连接 Claude Code、Codex 等 harness
- 在 Slurm 集群上复现论文中的 agent 基准测试

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L30: Evolving Infra is an LLM serving system that adapts itself to the agent workload **purely online**,
> L64: Evolving Infra is set up and run by your coding agent (Claude Code, Codex, ...): each task below
> L111: |`AGENTS.md`, `skills/`|Agent-native instructions and operational skills for coding agents|

## 星数曲线

```mermaid
xychart-beta
    title "mit-han-lab/EvolvingInfra 星数(近 25 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 146 --> 495
    line [175, 182, 188, 191, 197, 199, 205, 209, 213, 215, 216, 219, 222, 239, 252, 255, 257, 447, 453, 456, 458, 460, 463, 465, 466]
```

2026-11-24 175 → 2026-12-23 466（+291）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `ce2cf025adfc` · [字段定义](../../DATASET.md)*
