# NVIDIA/Personal-AI-Router

⭐ 1,874 · Go · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/NVIDIA/Personal-AI-Router) · 组织维护

**把局域网内多台电脑的本地推理虚拟汇聚并按负载路由**

PAIR 是面向同一网络内多台兼容计算机的本地推理路由器：发现参与节点、管理所支持的推理引擎，并暴露 Ollama 兼容、OpenAI 兼容与 Anthropic Messages API 的本地代理端点；独立请求按引擎可用性、模型可用性与当前负载路由到合适节点。每请求路由到单节点，不做 GPU 显存池化、跨机分片或请求切分。提供 Windows/Linux/macOS 安装包，可从源码构建，另有终端界面。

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

- 发现网络内节点并按引擎/模型可用性与负载路由请求
- 提供 Ollama 兼容、OpenAI 兼容与 Anthropic Messages API 本地代理端点
- 桌面应用可一键安装 Ollama、LM Studio、llama.cpp、vLLM 引擎与下载模型
- 六位 PIN 配对组网，跨 Windows/Linux/macOS 混合节点

## 适用场景

- 家庭局域网内多台电脑共享跑本地模型
- 多 agent 应用并发请求分发到不同节点
- 无桌面环境的机器用终端界面参与路由集群

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: local inference router for a group of compatible computers on the same network. It discovers participating nodes,
> L8: manages supported inference engines, and presents local proxy endpoints for
> L10: Independent requests can be routed to eligible nodes according to engine

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/Personal-AI-Router 星数(近 23 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1810 --> 1879
    line [1815, 1819, 1821, 1823, 1824, 1828, 1833, 1837, 1838, 1840, 1843, 1849, 1852, 1857, 1858, 1857, 1858, 1862, 1863, 1866, 1872, 1874, 1874]
```

2026-12-03 1,815 → 2027-01-02 1,874（+59）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `437cc505f4c2` · [字段定义](../../DATASET.md)*
