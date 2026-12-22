# tecno-consultores/llm-lab

⭐ 20 · Shell · GPL-2.0 · 推送 2026-11-21 · [GitHub](https://github.com/tecno-consultores/llm-lab) · [官网](https://www.tecnoconsultores.net/) · 组织维护

**一套 Docker Compose 编排，一键部署 N8N/OpenWebUI/Ollama 等服务栈**

面向需要本地自托管 LLM 工作流的团队，通过 docker compose profiles 组织十多个服务：核心栈含 N8N（配 PostgreSQL+KeyDB、worker/runner）、OpenWebUI、Ollama（Nvidia/AMD ROCm/CPU 三种 profile 互斥）、EvolutionAPI、OpenCode、Hermes Agent；补充服务含 Qdrant、SearXNG、Browserless、NGINX Proxy Manager 等。README 给出各服务的架构（AMD64/ARM64/GPU）支持表、健康检查、默认端口与内部 URL，并提供 .env 配置、secrets 占位符生成与停止清理命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按 docker compose profile 启停各服务，核心栈一条命令启动
- Ollama 提供 Nvidia/AMD ROCm/CPU 三种互斥 profile
- 表格列出各服务的 AMD64/ARM64/GPU 支持与健康检查
- 包含 secrets 生成流程与安全文档指引

## 适用场景

- 本地搭建自动化工作流与 LLM 问答服务
- 统一编排 N8N、向量库与本地模型推理服务
- 自托管集成 EvolutionAPI 等消息服务

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L17: 3. Start the core automation and UI stack (`N8N` with `PostgreSQL` + `KeyDB`, workers, runners, and `OpenWebUI`):
> L25: |Project|AMD64|ARM64|GPU|Ollama|Depends on|Profile|

## 星数曲线

```mermaid
xychart-beta
    title "tecno-consultores/llm-lab 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-12-15", "2026-12-22"]
    y-axis "stars" 18 --> 21
    line [19, 20, 20]
```

2026-11-23 19 → 2026-12-22 20（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `6442b3b48734` · [字段定义](../../DATASET.md)*
