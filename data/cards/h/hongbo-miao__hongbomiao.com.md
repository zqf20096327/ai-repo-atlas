# hongbo-miao/hongbomiao.com

⭐ 303 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/hongbo-miao/hongbomiao.com) · [官网](https://www.hongbomiao.com) · 个人维护

**个人研发实验室仓库：以统一架构实践多种技术栈**

作者的个人研发与知识分享仓库，以一张整体架构图串联 Web、iOS/Android、桌面、多语言 API 服务器（Rust/Go/Python/Node.js）、云原生、监控与数据处理等多条技术线。LLM 相关部分以组件形式出现：iOS 端 MLX 微调与推理框架、ASR/TTS 框架，Rust 端 LLM 应用框架与 OpenAI API 库，Python 端 LLM agent 框架、嵌入模型与向量数据库。README 主要为技术栈清单，未见安装步骤说明；作者自述架构复杂并提示需理解权衡。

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

- 多语言 API 服务器技术栈（Rust axum、Go Gin、Python FastAPI、Node.js Express）
- iOS 端集成 MLX/WhisperKit/Core ML 系列本地模型运行框架
- 云原生与可观测性组件清单（Kubernetes、Grafana 全家桶、OpenTelemetry）
- 架构图展示仓库整体结构

## 适用场景

- 参考多技术栈在同一仓库中的组合与集成方式
- 了解本地端侧模型（MLX/Core ML）相关框架选型
- 参考 Kubernetes 与监控/数据管道组件的搭配

## 场景标签

 · 领域:软件工程/技术实验

## 证据(README 行号)

> L36: A personal research and development (R&D) lab that facilitates the sharing of knowledge.
> L40: The diagram illustrates the repository's architecture, which is considered overly complex. It is essential to thoro
> L175: - **PydanticAI** - Large language model (LLM) agent framework

## 星数曲线

```mermaid
xychart-beta
    title "hongbo-miao/hongbomiao.com 星数(近 7 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-28", "2026-12-07", "2026-12-12", "2026-12-18", "2026-12-19"]
    y-axis "stars" 298 --> 304
    line [300, 299, 300, 301, 302, 303, 303]
```

2026-11-20 300 → 2026-12-19 303（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `8dfb2f474b07` · [字段定义](../../DATASET.md)*
