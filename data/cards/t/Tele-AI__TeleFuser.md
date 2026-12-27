# Tele-AI/TeleFuser

⭐ 40 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/Tele-AI/TeleFuser) · [官网](https://tele-ai.github.io/TeleFuser/) · 组织维护 · 中文 README

**面向世界模型与多模态生成的流式推理服务框架**

TeleFuser 是面向实时世界模型与多模态生成的开源流式推理与服务框架，提供连续视频生成、有状态会话、双向控制、多 GPU 分布式推理、FastAPI 服务与 LiveKit WebRTC 流式传输。内置基于 actor 的流式流水线调度器、Triton 内核与量化/卸载/缓存等优化组件，暴露任务 API 与 OpenAI 兼容的图像/视频 API。通过 pip 从源码安装，可选 CUDA 扩展需自行构建，LiveKit 服务端与 coturn 需另行部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持连续视频生成、有状态会话与双向控制循环的流式运行时
- 基于 actor 的流式调度器：有状态阶段、背压、会话排序与资源组
- 多 GPU 执行：张量并行、序列并行、可选 Ray worker 与分布式服务副本
- 提供 telefuser serve 与 stream-serve，任务 API 及 OpenAI 兼容图像/视频 API

## 适用场景

- 将世界模型以 WebRTC 流式会话形式实时提供给浏览器交互
- 批量运行文生视频/文生图像推理并经 HTTP 任务 API 调用
- 在多 GPU 环境下以序列/张量并行运行大型视频生成流水线
- 为语音驱动动画、VLA 会话等负载搭建有状态推理服务

## 场景标签

`视频生成` `图像生成` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L12: TeleFuser is an open-source streaming inference and serving framework for real-time world models and multimodal
> L83: - **Inference optimization stack**: Triton kernels, optimized attention backends, quantization, offload, feature ca
> L84: - **Unified serving**: Local Python API, `telefuser serve` for task APIs, and `telefuser stream-serve` for LiveKit

## 星数曲线

```mermaid
xychart-beta
    title "Tele-AI/TeleFuser 星数(近 6 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 35 --> 41
    line [36, 37, 38, 39, 40, 40]
```

2026-11-28 36 → 2026-12-27 40（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `6965f2ad6ab0` · [字段定义](../../DATASET.md)*
