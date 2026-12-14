# metergraph/ezswap

⭐ 8 · Go · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/metergraph/ezswap) · [官网](https://www.metergraph.dev/reduce-costs/?utm_source=github&utm_medium=referral&utm_campaign=ezswap&utm_content=repo_about) · 组织维护

**评测工具：用自身流量测试应用/Agent 换用更便宜模型的可行性**

Go 编写的 CLI 工具，通过两种方式评估换模型的影响：一是重放（replay）已有 trace 文件中的调用，逐调用点/Agent 步骤比较答案变化；二是重跑（rerun）整个 agent 命令，比较每任务最终状态与轮次、token、成本、耗时。以当前模型自身重跑作噪声基线，配对符号检验标注差异是否超出噪声。每次重放先估价、经确认后花费并受预算上限约束；支持 Langfuse/OpenTelemetry/Helicone/LiteLLM trace 或本地代理录制，输出终端报告、交互式浏览器或单文件 HTML。不给出换不换的建议。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 逐调用点敏感性地图（map）与整轨迹对比（run）两种视角
- 以当前模型自身重跑作噪声基线，配对符号检验判定差异
- 重放前估价、确认后花费、--budget 预算上限
- 读取 Langfuse/OTel/Helicone/LiteLLM trace 或本地代理录制

## 适用场景

- 评估我的应用能否把分类等调用点换到更便宜的小模型
- 在真实流量上比较候选模型的成本与输出一致性
- 录制 Agent 调用后在测试环境重跑对比多个模型

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L8: **Find out whether your app or agent can move to a cheaper model, from its
> L82: - **Your traces, or a recording.** Reads Langfuse exports, OpenTelemetry
> L86:  LiteLLM, Ollama, or your own base URL, with your own keys.

## 星数曲线

```mermaid
xychart-beta
    title "metergraph/ezswap 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-14"]
    y-axis "stars" 6 --> 9
    line [7, 8, 8]
```

2026-12-04 7 → 2026-12-14 8（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `df545b613f0b` · [字段定义](../../DATASET.md)*
