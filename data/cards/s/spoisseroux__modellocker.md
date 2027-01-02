# spoisseroux/modellocker

⭐ 4 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/spoisseroux/modellocker) · 个人维护

**自托管开放权重模型管理与归档服务器，供局域网各机拉取**

以单个 Docker 容器运行在 NAS 或服务器上的模型管理器、服务器与归档：模型只从互联网下载一次，网络内其他机器通过 Ollama、llama.cpp、LM Studio、ComfyUI、HF_ENDPOINT 或 OpenAI 兼容 /v1 端点从局域网加载。每个修订版固定到上游 commit 并按 SHA-256 校验，上游仓库删除/改gate后本地副本保留；pickle 权重进入隔离区不被分发。提供 Web UI、JSON API 与内置 MCP 服务器，可描述各机器硬件并估算模型能否运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 修订版固定到上游 commit，定期重哈希，上游消失副本仍在
- pickle 权重隔离机制，只服务 safetensors/GGUF 或人工放行版本
- 内置 MCP 服务器与作用域 API key（read/queue/mutate）
- 按机器描述（GPU/内存）估算模型分配与 tokens per second

## 适用场景

- 家庭/小团队 NAS 上集中存放模型，各机局域网加载
- 防止上游仓库删除或改许可导致模型丢失
- 用 Agent 通过 MCP 搜索、下载并部署模型
- 在多台不同硬件的机器间判断模型是否跑得动

## 场景标签

 · 领域:LLM 基础设施/模型管理

## 证据(README 行号)

> L15: ModelLocker is a self-hosted model manager, server and archive for open-weight AI models, running as one container
> L16: on your NAS or server. Download a model once and every machine on your network loads it from there: Ollama,
> L17: llama.cpp, LM Studio, ComfyUI, Hugging Face tools, OpenAI-compatible harnesses and agents over MCP.

## 星数曲线

```mermaid
xychart-beta
    title "spoisseroux/modellocker 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `1719141fcd50` · [字段定义](../../DATASET.md)*
