# lemonade-sdk/lemonnetes

⭐ 9 · Rust · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/lemonade-sdk/lemonnetes) · 组织维护

**给团队在 Kubernetes 上编排本地 Lemonade AI 服务的原型工具**

Lemonnetes（简称 l8s）是一个实验性原型项目，目标是让团队通过一个私有 AI 端点使用本地模型：在单主机或多主机的 Kubernetes（已测试 K3s）上运行 Lemonade 服务器，经网关向任意 OpenAI 兼容应用提供 HTTPS 访问，每人持有独立密钥，不同数据标签的会话路由到不同引擎。模型可由 GPU（Vulkan/ROCm/CUDA）、NPU 或 CPU 服务。还可通过 Coder 在锁定 pod 中为每人托管 Claude Code 等浏览器内 agent 工作区。声明为实验性原型，预期会有破坏性变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 网关为每人签发独立密钥并经 HTTPS 提供 OpenAI 兼容端点
- 支持 Vulkan、ROCm、CUDA GPU、NPU 与 CPU 多种 Lemonade 后端
- 通过 Coder 在锁定 pod 中托管浏览器内 agent 工作区，模型调用全部走网关
- 提供 Prometheus + Perses 面板查看各主机 GPU/CPU/内存与网关流量

## 适用场景

- 给团队搭一个不调用云端模型的私有 AI 端点
- 为每人提供带独立密钥和隔离工作区的本地 agent 环境
- 在一台或多台主机上用 Kubernetes 编排本地模型服务

## 场景标签

`推理引擎` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: Goal: one private AI endpoint for your team, with the easy deployment of Lemonade and the controls and scale of Kube
> L12: Today Lemonnetes runs Lemonade's server on Kubernetes, on one host or several. People and their AI agents connect w
> L14: Lemonnetes also hosts agents. Each person gets a workspace in their browser, hosted by Coder in a locked-down pod, 

## 星数曲线

```mermaid
xychart-beta
    title "lemonade-sdk/lemonnetes 星数(近 6 点)"
    x-axis ["2026-12-05", "2026-12-10", "2026-12-13", "2026-12-18", "2026-12-23", "2026-12-25"]
    y-axis "stars" 3 --> 10
    line [4, 5, 6, 8, 9, 9]
```

2026-12-05 4 → 2026-12-25 9（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `7444cf2af5b9` · [字段定义](../../DATASET.md)*
