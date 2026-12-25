# nullata/llamaMan

⭐ 22 · Python · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/nullata/llamaMan) · [官网](https://nickscripts.com) · 个人维护

**本地 llama.cpp 实例的编排管理器：统一端点启动/监控/集群**

llamaMan 是本地推理服务器的编排引擎，自身不含推理代码：通过 Docker socket 以 sibling 容器方式启动、休眠、唤醒和驱逐 llama.cpp 或 Strata 实例，并在 :42069 提供兼容 Ollama、OpenAI 与 Anthropic 的单一 API 入口。功能覆盖模型库与 Hugging Face 下载、逐字段暴露 llama-server 参数的启动表单、按需自动启动与 LRU 驱逐、GPU/吞吐/延迟监控与请求日志、可选多节点集群与负载均衡、用户账号与 API key 认证，以及依赖 MariaDB 的可选知识库与 MCP server。要求宿主机有 Docker，GPU 通过 NVIDIA Container Toolkit、ROCm、Intel Arc 或纯 CPU 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 Docker socket 启动/休眠/唤醒/驱逐 llama.cpp 与 Strata 容器实例
- 在 :42069 提供 Ollama、OpenAI、Anthropic 兼容代理，Open WebUI 可直接接入
- 模型按需自动启动，达到并发上限时 LRU 驱逐最长闲置模型
- 可选多节点集群：共享数据库、共享队列负载均衡与聚合面板

## 适用场景

- 在一台或多台机器上集中管理多个本地 llama.cpp 推理实例
- 用统一 API 端点把本地模型接入 Open WebUI 或任意 OpenAI/Ollama 客户端
- 按 GPU 型号（NVIDIA/AMD/Intel/CPU）自动选择对应的 llama.cpp 镜像
- 为 MCP 客户端暴露基于自有嵌入模型的知识库检索

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Launch, sleep, wake and evict llama.cpp and Strata containers on one machine or a whole cluster,
> L25: llamaMan is an orchestration engine for local inference servers. It has no inference code and no GPU dependency of 
> L36: **🔌 Ollama, OpenAI + Anthropic proxy on `:42069`**

## 星数曲线

```mermaid
xychart-beta
    title "nullata/llamaMan 星数(近 8 点)"
    x-axis ["2026-11-26", "2026-11-29", "2026-11-30", "2026-12-10", "2026-12-13", "2026-12-22", "2026-12-24", "2026-12-25"]
    y-axis "stars" 15 --> 23
    line [16, 17, 18, 19, 20, 21, 22, 22]
```

2026-11-26 16 → 2026-12-25 22（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `f28dd91e1b13` · [字段定义](../../DATASET.md)*
