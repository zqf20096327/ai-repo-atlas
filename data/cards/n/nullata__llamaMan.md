# nullata/llamaMan

⭐ 21 · Python · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/nullata/llamaMan) · [官网](https://nickscripts.com) · 个人维护 · 中文 README

**为本地 llama.cpp/Strata 实例提供浏览器端启动、监控、集群与代理管理**

本地推理服务器的编排引擎：自身不含推理代码，通过 Docker socket 以兄弟容器方式启动 llama.cpp 与 Strata 实例，并统一暴露 Ollama 与 OpenAI 兼容 API（:42069）。模型按需启动/唤醒，并发超限时按 LRU 逐出；可选多节点集群共享数据库与共享队列负载均衡。附带模型库与 Hugging Face 下载器、GPU/吞吐监控、请求日志、API key 认证、可选知识库与 MCP 服务端。以 Docker Compose 部署，许可证为 Elastic License 2.0（禁止作为托管服务提供）。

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

- 统一 Ollama/OpenAI 兼容代理端点，Open WebUI 可直接接入
- 按需启动与 LRU 逐出；多节点集群共享队列负载均衡
- 模型库支持 Hugging Face 拉取（限速、断点、自动重试）
- GPU 自动检测：NVIDIA/ROCm/Intel Arc/CPU，Vulkan 可选

## 适用场景

- 用一套 API 与浏览器面板管理多台机器上的 llama.cpp 实例
- 把 Open WebUI 接到本地模型池并按需自动启动
- 为团队提供带认证与请求日志的共享推理入口

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L25: llamaMan is an orchestration engine for local inference servers. It has no inference code and no GPU dependency of 
> L6:  behind a single Ollama- and OpenAI-compatible API, driven from a browser UI.
> L73: - Docker with access to `/var/run/docker.sock`

## 星数曲线

```mermaid
xychart-beta
    title "nullata/llamaMan 星数(近 8 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-29", "2026-11-30", "2026-12-10", "2026-12-13", "2026-12-22", "2026-12-23"]
    y-axis "stars" 14 --> 22
    line [15, 16, 17, 18, 19, 20, 21, 21]
```

2026-11-24 15 → 2026-12-23 21（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `562d1e602f4c` · [字段定义](../../DATASET.md)*
