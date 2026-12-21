# matthewdcage/llm-swarm-router

⭐ 29 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/matthewdcage/llm-swarm-router) · 个人维护

**为本地 LLM 后端组网的路由器：多机分摊推理负载**

一个运行在 macOS/Linux/Windows 上的本地 LLM mesh 路由协调器：在每台机器上运行轻量 agent，自动发现本机的 oMLX、Ollama、LM Studio、vLLM 等后端及自定义 OpenAI 兼容服务，通过 mDNS/token 在局域网内发现兄弟节点，将 agent 与 API 请求分布到多台机器以摊分推理负载，并对外暴露统一的 OpenAI 兼容端点（:11400/v1）与 Anthropic Messages 端点。提供 macOS 菜单栏应用、Linux deb/rpm+systemd、Windows zip 安装方式，以及 CLI/源码运行路径；含 web 仪表盘、model_pools、model_aliases、cloud_priority 等配置项。要求 Python 3.11+，面向已运行本地推理或多机 home lab 用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 自动扫描本机后端（oMLX/Ollama/LM Studio/vLLM 端口）并持久化 URL
- LAN mesh：mDNS 发现节点，token 鉴权，同模型负载自动溢出（local_spillover）
- 统一暴露 OpenAI 兼容与 Anthropic Messages 两个稳定端点
- web 仪表盘、netllm CLI（status/peers/models/doctor）

## 适用场景

- 把家里多台机器的 GPU 组成一个本地推理池
- 给 Cursor、Claude Code 等编辑器配一个统一 base_url
- 多后端多端口环境下避免逐项目维护 failover 列表

## 场景标签

`推理引擎` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L22: **The mesh router for local LLM backends.** Run a lightweight agent on each computer. It finds **oMLX**, **Ollama**
> L45: A **simple-to-install, simple-to-use LLM mesh coordinator** for macOS, Linux, and Windows. Each node runs **indepen
> L49: |OpenAI-compatible|`http://<host>:11400/v1`|

## 星数曲线

```mermaid
xychart-beta
    title "matthewdcage/llm-swarm-router 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-12-03", "2026-12-07", "2026-12-21"]
    y-axis "stars" 26 --> 30
    line [27, 28, 29, 29]
```

2026-11-22 27 → 2026-12-21 29（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `b58007cee1a3` · [字段定义](../../DATASET.md)*
