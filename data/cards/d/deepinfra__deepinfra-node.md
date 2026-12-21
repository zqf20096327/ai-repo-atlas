# deepinfra/deepinfra-node

⭐ 21 · TypeScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/deepinfra/deepinfra-node) · [官网](https://deepinfra.com/) · 组织维护

**面向 TypeScript 开发者的 DeepInfra 推理 API 官方封装**

DeepInfra 官方发布的 Node.js/TypeScript 客户端库，通过 npm 安装后调用 DeepInfra 托管的各类模型 API：文本生成、文本嵌入、文生图（SDXL 等）、语音识别、目标检测、token 分类、fill mask、图像分类、零样本图像分类、文本分类等任务均有对应封装类。此外提供 Sandboxes 功能，可创建隔离 Linux microVM，在其中运行 bash/python、读写文件、从 Docker Hub 等源拉取自定义镜像，并支持流式输出与 AbortSignal 中断。使用需自备 DeepInfra API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖 10 类推理任务的 TypeScript 客户端封装（文本生成/嵌入/文生图/语音识别/检测等）
- Sandboxes：创建隔离 Linux microVM，运行 bash/python 并支持自定义容器镜像
- typed 错误体系（AuthenticationError/RateLimitError/SandboxTimeoutError 等）
- exec/execStream 支持 AbortSignal 与流式输出

## 适用场景

- 在 Node.js 后端中调用 DeepInfra 托管的 LLM、嵌入、检测等模型
- 通过 Sandbox 在隔离 microVM 中运行不受信代码
- 为应用接入文生图与语音识别 API

## 场景标签

 · 领域:LLM 基础设施/推理 API 客户端

## 证据(README 行号)

> L1: # DeepInfra Node API Library
> L5: This library provides a simple way to interact with the DeepInfra API.
> L97: ### Use text generation models

## 星数曲线

```mermaid
xychart-beta
    title "deepinfra/deepinfra-node 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-11-22 21 → 2026-12-21 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `257c142c548b` · [字段定义](../../DATASET.md)*
