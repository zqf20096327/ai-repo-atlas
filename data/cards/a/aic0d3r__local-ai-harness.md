# aic0d3r/local-ai-harness

⭐ 50 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/aic0d3r/local-ai-harness) · [官网](https://aic0d3r.github.io/local-ai-harness/) · 个人维护

**为本地 GPU 安装并调优 LLM 引擎并自动配置编码 agent 的工具**

检测硬件、按实测 prefill/decode 速度选择并安装本地推理引擎（十二种，含自有引擎与已有 Ollama/vLLM 等），每次切换模型或引擎自动重调编码 agent 的上下文、输出上限、采样等参数；升级自测、失败回滚、标记降速，并支持多并行子 agent 流、token 压缩栈与 taint-gate 安全检查。Linux 完整支持，Windows 为 beta，macOS 仅连接。通过 git clone 源码运行。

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

- 一条命令切换引擎/模型并自动重调 agent 配置
- 升级自测失败自动回滚并标记超 5% 降速
- 并行 pi 子 agent 流，按 GPU 扩展性开启服务器槽位
- tool-trim、语义搜索、sidecar 等 token 节省机制

## 适用场景

- 为本地 GPU 挑选并安装匹配的 LLM 推理引擎
- 让 Claude Code 等编码 agent 接入本地模型
- 长时间编码会话中减少 token 与 prefill 开销
- 在本地安全测试中加载 abliterated 权重并有风险审批

## 场景标签

`推理引擎` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L1: # Local AI Harness: fastest local LLM engine for your hardware, tuned for coding
> L34: limits, greedy sampling loops on tool calls, and dynamic prompts bust the prefix cache on every turn. Local AI Harn
> L75: Run `./harness use <engine>` or `./harness config` to swap among twelve local engines (CIRU, halogen, osmos, Strata

## 星数曲线

```mermaid
xychart-beta
    title "aic0d3r/local-ai-harness 星数(近 10 点)"
    x-axis ["2026-11-22", "2026-11-29", "2026-12-02", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 37 --> 51
    line [38, 39, 40, 43, 44, 46, 48, 49, 50, 50]
```

2026-11-22 38 → 2026-12-21 50（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `7d1d40c63963` · [字段定义](../../DATASET.md)*
