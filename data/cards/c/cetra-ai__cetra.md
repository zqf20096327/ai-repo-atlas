# cetra-ai/cetra

⭐ 7 · Rust · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/cetra-ai/cetra) · [官网](https://cetra.sh/) · 组织维护

**自托管 LLM 与 AI agent 可观测性平台（单 Rust 二进制）**

以单个 Rust 二进制提供 LLM/agent 可观测性平台：摄取 OpenTelemetry OTLP（HTTP+gRPC）追踪，自动归一化 gen_ai.*/OpenInference/OpenLLMetry 等 80+ SDK；内置列式存储、SQL 控制台、在线 LLM 评估、问题聚类回归标记与告警，含 `cetra agents setup` 跟踪 10 种编码 agent 的支出流向，并提供只读 MCP 与本地磁盘/S3 存储。核心 MIT，企业访问控制模块为 Elastic 2.0；另有云服务免费层。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 Rust 二进制含摄取、存储、SQL、evals、告警、MCP 与 UI
- OpenTelemetry 原生，兼容 80+ SDK（gen_ai.*/OpenInference/OpenLLMetry）
- `cetra agents setup` 一条命令跟踪 10 种编码 agent（支持 metadata-only 模式）
- 内置在线 LLM judges、实验对比、问题聚类与 Slack/邮件/HMAC 告警

## 适用场景

- 自托管追踪生产环境 LLM/agent 调用的延迟、成本与错误
- 跟踪团队编码 agent 在各代码库上的支出与结果
- 对比不同 prompt/模型版本的评分、延迟与成本实验
- 对错误与低评分样本聚类分诊并设置回归告警

## 场景标签

`LLM 可观测性` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: ### Open-source LLM & AI agent observability in one Rust binary.
> L22: - **Single Rust binary.** Ingestion, columnar storage, SQL engine, evals, alerts, MCP and UI in one process. Local 
> L24: - **AI agents & coding agents.** Nested agent/tool timelines, plus `cetra agents setup` for 10 coding agents (metad

## 星数曲线

```mermaid
xychart-beta
    title "cetra-ai/cetra 星数(近 5 点)"
    x-axis ["2026-12-09", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-19"]
    y-axis "stars" 2 --> 8
    line [3, 5, 6, 7, 7]
```

2026-12-09 3 → 2026-12-19 7（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `a5e58ecdbe4e` · [字段定义](../../DATASET.md)*
