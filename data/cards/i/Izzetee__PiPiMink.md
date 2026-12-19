# Izzetee/PiPiMink

⭐ 30 · Go · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/Izzetee/PiPiMink) · 个人维护

**按你的实际任务为每个 prompt 选择最合适 LLM 的 Go 路由服务**

PiPiMink 是一个 Go 编写的 LLM 路由代理服务：每次聊天请求先由可配置的 meta-model 结合模型自述能力标签、用户自定义基准分数与平均响应时间（仅作平局决胜）做出路由决策，再转发给选中模型。基准套件覆盖编码、推理、指令遵循、创意写作、摘要与事实问答，由用户配置的 LLM judge 打分。对外暴露 OpenAI 兼容与 Ollama 兼容端点，现有客户端无需改动，内置管理控制台、Prometheus 指标与 API-key/OAuth2 认证。数据存于 PostgreSQL，通过启动脚本或预构建容器镜像运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于自述能力标签+自定义基准分数+延迟平局决胜的三级路由信号
- 暴露 OpenAI 兼容（/v1/chat/completions）与 Ollama 兼容端点的 drop-in 代理
- 内置多类别基准套件，LLM judge 打分且严格度 1-5 可调
- 路由决策按 prompt 哈希做 TTL+LRU 内存缓存

## 适用场景

- 在多个已接入的 LLM 提供商间按任务类型自动分配请求
- 用自己工作流相关的基准任务衡量哪个模型更适合自己
- 让 Open WebUI 等客户端以单一模型形式接入并内部路由

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L8: PiPiMink is a Go service that routes each prompt to the LLM most likely to produce the best response — **for you spe
> L103: |`POST /v1/chat/completions`|OpenAI-compatible (streaming supported)|
> L105: |`POST /api/chat`, `GET /api/tags`|Ollama-compatible|

## 星数曲线

```mermaid
xychart-beta
    title "Izzetee/PiPiMink 星数(近 3 点)"
    x-axis ["2026-11-20", "2026-11-26", "2026-12-19"]
    y-axis "stars" 28 --> 31
    line [29, 30, 30]
```

2026-11-20 29 → 2026-12-19 30（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `fbe4a43d0d1d` · [字段定义](../../DATASET.md)*
