# NVIDIA/Personal-AI-Router

⭐ 1,833 · Go · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/NVIDIA/Personal-AI-Router) · 组织维护

**把本地推理请求分配到家中多台设备的路由器**

NVIDIA PAIR 是同一网络内多台兼容计算机的本地推理路由器：发现参与节点，管理支持的推理引擎（Ollama、LM Studio、llama.cpp、vLLM），并呈现 Ollama 兼容、OpenAI 兼容与 Anthropic Messages API 的本地代理端点；独立请求按引擎可用性、模型可用性与当前负载路由到节点。面向并发本地工作负载（如多 agent 应用），提示与响应保留在本地网络。路由以请求为单位，不做 GPU 显存池化、跨机合并、模型分片或请求内拆分。提供 Windows/Linux/macOS 安装包、源码构建与终端界面。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 Ollama/OpenAI/Anthropic Messages 兼容的本地代理端点
- 按引擎、模型可用性与负载将独立请求路由到节点
- 支持 Windows、Linux、macOS 节点互相配对组成集群
- 内置引擎安装器，可在节点上下载安装 Ollama/LM Studio/llama.cpp/vLLM

## 适用场景

- 家里多台电脑分担本地 LLM 推理请求
- 多 agent 应用并发调用本地模型
- 通过 PIN 配对组建跨操作系统的推理集群

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: local inference router for a group of compatible computers on the same network. It discovers participating nodes,
> L9: Ollama-compatible, OpenAI-compatible, and Anthropic Messages API requests.
> L10: Independent requests can be routed to eligible nodes according to engine

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/Personal-AI-Router 星数(近 23 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 1727 --> 1842
    line [1736, 1745, 1746, 1763, 1768, 1770, 1774, 1779, 1782, 1784, 1786, 1787, 1796, 1800, 1804, 1815, 1819, 1821, 1823, 1824, 1828, 1833, 1833]
```

2026-11-12 1,736 → 2026-12-11 1,833（+97）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `3ecd4c1e679b` · [字段定义](../../DATASET.md)*
