# Harry-2546/llm-inference-bench

⭐ 21 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/Harry-2546/llm-inference-bench) · 个人维护

**多 GPU LLM 推理服务基准测试工具集与方法论**

提供多 GPU LLM 推理服务的可复现基准测试工具，核心是一套测量规则：用步骤速率而非 tok/s 做跨引擎对比、锁定首跑排除冷启动、锁定频率归因瓶颈、先测噪声地板、同脚本产出对比数字等。开发基于 4×RTX 5090 平台（vLLM TP4+EP、NVFP4、MTP 投机解码），并记录了向 vLLM/FlashInfer 上游提交的补丁，附多轮可复现的性能数据表。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 10 条基准测量方法论规则（跨引擎对比、噪声地板、锁定时钟归因）
- 可复现的多轮基准数据，脚本与原始日志随仓库发布
- 记录向 vLLM（8 个 PR）与 FlashInfer（2 个 PR）的上游提交
- 基于 5,130 条真实 agent 请求统计构建的重放负载

## 适用场景

- 在多 GPU 环境下复现 LLM 推理性能测试
- 按相同方法论对比不同 vLLM 配置/引擎的性能
- 参考测量规则避免基准测试中的常见误判

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L1: # llm-inference-bench
> L3: Reproducible benchmark harnesses and measurement discipline for multi-GPU LLM serving — developed on a 4×RTX 5090 ri
> L5: These are the tools behind every performance number I publish. The point of this repo is less the scripts and more t

## 星数曲线

```mermaid
xychart-beta
    title "Harry-2546/llm-inference-bench 星数(近 5 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 10 --> 22
    line [11, 13, 17, 21, 21]
```

2026-12-26 11 → 2027-01-01 21（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `456ee5600e99` · [字段定义](../../DATASET.md)*
