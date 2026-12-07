# geeks-accelerator/ollama-herd

⭐ 38 · Python · MIT · 推送 2026-12-01 · [GitHub](https://github.com/geeks-accelerator/ollama-herd) · [官网](https://ollamaherd.com) · 组织维护

**把自有 Mac/Linux/Windows 机器组成一个 AI 推理端点的路由器**

以 Python 包形式提供的智能路由层：将多台已有机器（Apple Silicon Mac、Linux 服务器、Windows PC）上的 Ollama/MLX 后端聚合成单一端点，提供 OpenAI、Ollama、Anthropic 兼容 API。核心机制包括 8 信号打分路由（温度、内存、队列、延迟等）、mDNS 自动发现、实时仪表盘、模型回退链、每设备容量学习和 57 项健康检查。路由 LLM、视觉、嵌入、图像生成与语音转写五类模型；图像生成与语音转写后端仅限 Apple Silicon。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI/Ollama/Anthropic 兼容单一端点，Claude Code 与 Codex 可直连本地模型
- mDNS 零配置自动发现节点，两条命令组网
- 8 信号打分路由、自动重试与模型回退链
- 168 槽每周容量学习与 57 项自动化健康检查

## 适用场景

- 把家里多台 Mac/服务器组成本地 LLM 集群给 Claude Code 使用
- 让多个 AI 客户端通过一个 URL 访问全部本地模型
- 按设备负载自动分配推理请求并跟踪各应用用量

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L8: Ollama Herd is an open-source smart AI router that turns the machines you already own (Apple Silicon Macs, Linux ser
> L21: - **No config files, no Docker required, no Kubernetes**: two commands, mDNS auto-discovery (a container image is t
> L225: - **`herd`** — FastAPI server with scoring, queues, streaming proxy, trace store, health engine, and dashboard

## 星数曲线

```mermaid
xychart-beta
    title "geeks-accelerator/ollama-herd 星数(近 7 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-14", "2026-11-26", "2026-12-02", "2026-12-07"]
    y-axis "stars" 27 --> 39
    line [28, 34, 35, 36, 37, 38, 38]
```

2026-11-07 28 → 2026-12-07 38（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `eade424de193` · [字段定义](../../DATASET.md)*
