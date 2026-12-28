# KPST-LAB/Qml-engine

⭐ 15 · C++ · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/KPST-LAB/Qml-engine) · [官网](https://kpst-lab.github.io/Qml-engine/) · 组织维护 · 中文 README

**企业级有状态多模态推理引擎：会话持久化与超窗记忆服务**

用 C++17 和 CUDA 编写的 LLM/VLM/VLA 与生成模型服务引擎，通过 OpenAI 兼容 HTTP API 提供推理。核心机制：KV 缓存与会话持久化在服务端，TAWT 将超出上下文窗口的最旧对话轮次归档，RIG 在需要时召回归档轮次，使对话记忆超出窗口限制且无需客户端改动。支持 MoE 专家在 GPU/内存/SSD 间分级卸载、多租户隔离、AES-256-GCM 加密会话与审计记录。AGPL-3.0 或商业许可双授权，源码编译构建，可执行文件与容器镜像尚在路线图中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- TAWT 归档 + RIG 召回实现超上下文窗口的会话记忆，默认开启且无需客户端改动
- KV 缓存持久化，服务重启后会话可继续
- MoE 专家跨 GPU/主机内存/NVMe 卸载，多 GPU 执行
- 多租户隔离、加密会话与链式审计记录

## 适用场景

- 自托管长对话 LLM 服务，避免客户端每轮重发全部历史
- 多用户/多租户环境下的隔离推理服务部署
- 在边缘设备（Jetson）上以显存卸载运行 MoE 模型
- 同一服务端承载文本、视频、图像、音乐生成工作负载

## 场景标签

`推理引擎` `多模态` · 领域:感知与多模态

## 证据(README 行号)

> L3: **Qml-engine is an enterprise-grade, stateful multimodal AI serving engine for long-running, multi-user and
> L4: multi-tenant workloads** — LLM, VLM, VLA and generation models behind an OpenAI-compatible HTTP API, in C++17 and CU
> L58: |Continuity|TAWT moves the oldest turns to an archive when the context is full; RIG puts the archived turns a quest

## 星数曲线

```mermaid
xychart-beta
    title "KPST-LAB/Qml-engine 星数(近 4 点)"
    x-axis ["2026-12-21", "2026-12-24", "2026-12-27", "2026-12-28"]
    y-axis "stars" 11 --> 16
    line [12, 13, 15, 15]
```

2026-12-21 12 → 2026-12-28 15（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `70a5b8a6feee` · [字段定义](../../DATASET.md)*
