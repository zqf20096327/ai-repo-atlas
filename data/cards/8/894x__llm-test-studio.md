# 894x/llm-test-studio

⭐ 14 · Go · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/894x/llm-test-studio) · 个人维护 · 中文 README

**LLM API 测试与基准工具：验证兼容性、压测并对比渠道**

开源的 LLM API 测试与基准工具，含桌面应用与 Go CLI 两种形态。功能覆盖 OpenAI 兼容 Chat Completions 的兼容性校验（SSE 流式、tool calls、结构化输出、多模态输入、token 用量与错误）、固定并发与开环负载压测（TTFT/TPOT/吞吐/SLA 指标）、同一逻辑模型跨渠道的报告对比（2–16 份报告对基线），以及基于 Inspect AI 的 GSM8K/AIME/MMLU-Pro 数据集评测。测试用例以文件形式组织，运行报告存于本地 SQLite，渠道密钥存于操作系统凭据库。Windows/macOS 提供安装包，CLI 支持自动化回归输出 JSON/JSONL。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容 API 兼容性校验：SSE、tool calls、结构化输出、多模态、token 用量
- 负载测试输出 TTFT、TPOT、吞吐与 SLA 失败指标
- 同一逻辑模型跨渠道的报告对比与基线比对
- 基于 Inspect AI 的本地数据集评测（GSM8K、AIME、MMLU-Pro）

## 适用场景

- 为自建或第三方 LLM 网关做 API 兼容性回归检查
- 对同一模型的不同供应商渠道做延迟与吞吐对比
- 压测端点并检查 TTFT 与 SLA 违约情况

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5:  Open-source LLM API testing and benchmarking.
> L7:  and compare performance across AI gateways, model providers, and self-hosted endpoints.
> L30: - **LLM dataset evaluation.** Run local Inspect AI evaluations on datasets such as GSM8K, AIME, and MMLU-Pro. Read 

## 星数曲线

```mermaid
xychart-beta
    title "894x/llm-test-studio 星数(近 6 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-22"]
    y-axis "stars" 9 --> 15
    line [10, 11, 12, 13, 14, 14]
```

2026-12-09 10 → 2026-12-22 14（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `f3436e873df2` · [字段定义](../../DATASET.md)*
