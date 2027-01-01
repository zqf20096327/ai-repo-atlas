# geeks-accelerator/ollama-herd

⭐ 44 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/geeks-accelerator/ollama-herd) · [官网](https://ollamaherd.com) · 组织维护

**把自有 Mac/Linux/Windows 机器组成一个本地模型路由端点**

提供 router（herd，FastAPI 服务）与 node（herd-node，指标采集代理）两个入口，将用户已有的 Apple Silicon Mac、Linux 服务器、Windows PC 组成统一端点，路由 LLM、embeddings、图像生成、语音转写与视觉请求。机制包括 8 信号打分路由、mDNS 自动发现、模型回退、容量学习、57 项健康检查与实时仪表盘。通过 pip 或 Homebrew 安装，无需配置文件与 Docker；图像生成与语音转写的 MLX 后端仅在 Apple Silicon 上提供，Windows 未做 CI 测试。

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

- OpenAI、Ollama、Anthropic Messages 兼容的单一端点
- 8 信号打分路由（温度、内存、队列深度、延迟等）与 mDNS 自动发现
- 覆盖 LLM/视觉/embeddings/图像生成/语音转写五类模型的路由
- 57 项自动健康检查与 168 槽周容量学习模型

## 适用场景

- 让 Claude Code 和 Codex 在自有硬件上的本地模型运行
- 多台 Mac/Linux 机器组成一个本地推理集群
- 为 Open WebUI、LangChain、Aider 等客户端提供统一 base_url
- 按应用打标追踪各团队/应用的用量与延迟

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L8: Ollama Herd is an open-source smart AI router that turns the machines you already own (Apple Silicon Macs, Linux ser
> L10: **Works with** Claude Code (Anthropic Messages API), Codex (OpenAI Responses API), Open WebUI, and any OpenAI- or O
> L21: - **No config files, no Docker required, no Kubernetes**: two commands, mDNS auto-discovery (a container image is t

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `611d29c3948f` · [字段定义](../../DATASET.md)*
