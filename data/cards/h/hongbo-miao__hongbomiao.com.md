# hongbo-miao/hongbomiao.com

⭐ 300 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/hongbo-miao/hongbomiao.com) · [官网](https://www.hongbomiao.com) · 个人维护

**个人研发实验室：全栈技术试验场与知识分享仓库**

作者 hongbo-miao 的个人 R&D 实验室仓库，通过一个完整项目实践并分享多领域技术：Web（React/Vite）、iOS（SwiftUI/MLX）、Qt 桌面、Rust/Go/Python/Node 多语言 API 服务器，以及 Kubernetes 云原生部署与 Grafana/Prometheus 全套可观测性栈。AI 相关部分以端侧与服务器侧 LLM/语音/视觉组件形式集成：MLX Swift LM、WhisperKit、PydanticAI、Rig、LanceDB 等。架构图作者自述 overly complex，提示引入技术前需权衡。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多语言 API 服务器（Rust axum / Go Gin / Python FastAPI / Node Express）
- iOS 端集成 MLX Swift LM、kokoro-ios、WhisperKit、Core ML Stable Diffusion 等端侧 AI 框架
- 完整 Kubernetes 云原生栈（RKE2/K3s、Cilium、Karpenter、NVIDIA GPU Operator）
- Grafana/Prometheus/OpenTelemetry 可观测性与 k6/Locust 负载测试

## 适用场景

- 参考多语言 API 服务器与云原生基础设施的工程组织方式
- 了解 iOS 端侧 LLM/ASR/TTS 框架（MLX、Core ML）的集成选型
- 参考 Kubernetes 部署与可观测性栈的搭建方案

## 场景标签

 · 领域:软件工程/技术实验场

## 证据(README 行号)

> L36: A personal research and development (R&D) lab that facilitates the sharing of knowledge.
> L40: The diagram illustrates the repository's architecture, which is considered overly complex. It is essential to thoro
> L84: - **MLX Swift LM** - Large language model (LLM) and vision language model (VLM) fine-tuning and inference framework

## 星数曲线

```mermaid
xychart-beta
    title "hongbo-miao/hongbomiao.com 星数(近 6 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-11", "2026-11-21", "2026-11-28", "2026-12-06"]
    y-axis "stars" 297 --> 301
    line [298, 299, 300, 299, 300, 300]
```

2026-11-06 298 → 2026-12-06 300（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `029f08b9a6ce` · [字段定义](../../DATASET.md)*
