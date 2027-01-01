# geeks-accelerator/ollama-herd

⭐ 44 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/geeks-accelerator/ollama-herd) · [官网](https://ollamaherd.com) · 组织维护

**自有 Mac/Linux/Windows 机器组成统一端点，路由 LLM/嵌入/图像/语音请求**

面向拥有多台本地机器的用户：把 Mac、Linux 服务器与 Windows PC 组成节点群，通过 mDNS 自动发现与 8 信号评分（热状态、内存、队列、延迟等）将请求路由到当前最合适的机器。提供 OpenAI、Ollama、Anthropic 兼容的单一端点，覆盖 LLM、嵌入、图像生成与语音转写五类模型，附实时仪表盘、健康检查（57 项）、模型回退与按应用统计。pip 或 Homebrew 安装，两条命令启动路由器与节点，无需配置文件；Windows 未经 CI 测试。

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

- mDNS 零配置自动发现，两条命令组网
- OpenAI/Ollama/Anthropic 兼容单一端点，支持 Claude Code 与 Codex
- 8 信号评分路由与模型回退、自动重试
- 实时仪表盘、57 项健康检查与按应用用量统计

## 适用场景

- 把家里多台 Mac/PC 组成本地推理集群供 Claude Code 使用
- 让 Agent 请求不再排队在单台 Ollama 机器上
- 统一给 Open WebUI、LangChain、Aider 等客户端提供本地模型
- 集中监控本地推理节点的健康与用量

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L8: Ollama Herd is an open-source smart AI router that turns the machines you already own (Apple Silicon Macs, Linux ser
> L21: - **No config files, no Docker required, no Kubernetes**: two commands, mDNS auto-discovery (a container image is t
> L196: Ollama Herd runs on **macOS, Linux, and Windows** — anywhere Ollama runs.

## 星数曲线

```mermaid
xychart-beta
    title "geeks-accelerator/ollama-herd 星数(近 10 点)"
    x-axis ["2026-12-03", "2026-12-09", "2026-12-12", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 37 --> 45
    line [38, 39, 40, 41, 42, 43, 42, 43, 44, 44]
```

2026-12-03 38 → 2027-01-01 44（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `202bec2b83d0` · [字段定义](../../DATASET.md)*
