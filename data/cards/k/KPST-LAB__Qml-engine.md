# KPST-LAB/Qml-engine

⭐ 16 · C++ · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/KPST-LAB/Qml-engine) · [官网](https://kpst-lab.github.io/Qml-engine/) · 组织维护

**面向企业长会话与多租户负载的有状态多模态模型推理服务引擎**

C++17 与 CUDA 实现的有状态推理服务引擎，通过 OpenAI 兼容 HTTP API 服务 LLM/VLM/VLA 与生成模型。核心机制：TAWT 将超出上下文窗口的最旧轮次移入会话存档，RIG 按需召回，使会话记忆超出窗口长度；KV 缓存持久化到磁盘并在重启后继续；MoE 专家跨 GPU/内存/NVMe 分层放置；支持多租户隔离、AES-256-GCM 加密会话、审计与治理策略。提供自身 Web UI 与数据库查询接口。pip 安装且无需编译。AGPL-3.0-only 或商业许可双许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- TAWT/RIG 机制使会话记忆超出上下文窗口，客户端无需修改
- KV 缓存与服务端会话持久化，重启后继续对话
- MoE 专家跨 GPU/主机内存/NVMe 分层卸载，多 GPU 执行
- 多租户隔离、加密会话、治理策略与审计记录

## 适用场景

- 部署支撑多用户长对话的持久会话推理服务
- 在企业本地/混合环境做多租户隔离的模型服务
- 在有限 GPU 显存上运行超出显存的大模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **Qml-engine is an enterprise-grade, stateful multimodal AI serving engine for long-running, multi-user and
> L4: multi-tenant workloads** — LLM, VLM, VLA and generation models behind an OpenAI-compatible HTTP API, in C++17 and CU

## 星数曲线

```mermaid
xychart-beta
    title "KPST-LAB/Qml-engine 星数(近 5 点)"
    x-axis ["2026-12-21", "2026-12-24", "2026-12-27", "2026-12-31", "2027-01-02"]
    y-axis "stars" 11 --> 17
    line [12, 13, 15, 16, 16]
```

2026-12-21 12 → 2027-01-02 16（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `93dae1f677d0` · [字段定义](../../DATASET.md)*
