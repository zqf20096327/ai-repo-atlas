# NVIDIA/Personal-AI-Router

⭐ 1,824 · Go · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/NVIDIA/Personal-AI-Router) · 组织维护

**家庭多机本地推理路由器：按负载分发请求到各节点**

NVIDIA PAIR 是运行于同一网络内多台兼容计算机的本地推理路由器：自动发现参与节点，管理其上的推理引擎，并提供 Ollama 兼容、OpenAI 兼容与 Anthropic Messages API 的本地代理端点，按引擎与模型可用性及当前负载将独立请求路由到合适节点。请求不拆分、不合并 GPU 内存。提供 Windows/Linux/macOS 安装包，也可从源码构建或用终端界面在无桌面的机器上运行，通过六位 PIN 配对组成集群。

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

- 以本地代理端点兼容 Ollama、OpenAI、Anthropic Messages API 请求
- 按引擎/模型可用性与负载将独立请求路由到节点
- 支持 Ollama、LM Studio、llama.cpp、vLLM 引擎的一键安装管理
- 六位 PIN 配对组网，桌面应用与终端界面两种操作方式

## 适用场景

- 在家庭多台电脑间分发多 agent 应用的并发本地推理请求
- 让提示词与响应保留在本地网络内
- 统一管理各机器上的推理引擎与模型下载

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: local inference router for a group of compatible computers on the same network. It discovers participating nodes,
> L10: Independent requests can be routed to eligible nodes according to engine
> L13: PAIR is useful for concurrent local workloads such as multi-agent applications.

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/Personal-AI-Router 星数(近 24 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 1648 --> 1840
    line [1664, 1721, 1734, 1736, 1745, 1746, 1763, 1768, 1770, 1774, 1779, 1782, 1784, 1786, 1787, 1796, 1800, 1804, 1815, 1819, 1821, 1823, 1824, 1824]
```

2026-11-07 1,664 → 2026-12-08 1,824（+160）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `ab60a6b3e71a` · [字段定义](../../DATASET.md)*
