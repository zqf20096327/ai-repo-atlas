# hongbo-miao/hongbomiao.com

⭐ 303 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/hongbo-miao/hongbomiao.com) · [官网](https://www.hongbomiao.com) · 个人维护

**个人研发实验室：跨 Web/移动/API/云原生的技术栈试验场**

一个个人维护的研发实验室仓库，以架构图与技术栈清单形式展示其覆盖的工程实践：Web（React/Vite）、iOS（SwiftUI、Core ML/MLX 推理框架）、Rust/Go/Python/Node 四套 API 服务、Kubernetes 云原生部署、Grafana/Prometheus 可观测性体系与数据处理管道。AI 相关内容以集成 LLM 应用框架（Rig、PydanticAI）与端侧推理框架（WhisperKit、MLX Swift LM）为主，README 未提供分步安装文档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖 Web、iOS、Android、Qt 桌面与四语言 API 服务的技术栈组合
- 集成 LLM 应用框架 Rig 与 PydanticAI，端侧 ASR/TTS/T2I 推理框架（WhisperKit、MLX、Core ML）
- Kubernetes 云原生栈（RKE2/K3s、Cilium、Karpenter、NVIDIA GPU Operator）与 Grafana/Prometheus 可观测性体系
- 以架构图说明仓库整体结构并提示其复杂度与权衡

## 适用场景

- 参考多语言 API 服务的工程组织方式（GraphQL、gRPC、认证、限流）
- 了解 Kubernetes 上部署与监控（GPU Operator、autoscaler、日志/追踪）的组件搭配
- 查看 iOS 端侧模型推理（ASR/TTS/文生图）框架选型

## 场景标签

 · 领域:软件工程/研发实验室

## 证据(README 行号)

> L36: A personal research and development (R&D) lab that facilitates the sharing of knowledge.
> L120: - **Rig** - Large language model (LLM) application framework
> L175: - **PydanticAI** - Large language model (LLM) agent framework

## 星数曲线

```mermaid
xychart-beta
    title "hongbo-miao/hongbomiao.com 星数(近 6 点)"
    x-axis ["2026-11-21", "2026-11-28", "2026-12-07", "2026-12-12", "2026-12-18", "2026-12-20"]
    y-axis "stars" 298 --> 304
    line [299, 300, 301, 302, 303, 303]
```

2026-11-21 299 → 2026-12-20 303（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 low · 依据 README sha `1ec44e6c25d1` · [字段定义](../../DATASET.md)*
