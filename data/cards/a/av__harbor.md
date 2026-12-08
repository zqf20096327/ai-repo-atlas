# av/harbor

⭐ 3,296 · Python · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/av/harbor) · [官网](https://discord.gg/8nDRphrhSF) · 个人维护

**一条命令拉起完整本地 LLM 服务栈的 CLI 与配套应用**

Harbor 提供 CLI 和桌面配套应用，通过 `harbor up` 一条命令用 Docker Compose 编排本地 LLM 服务栈：推理后端（Ollama、llama.cpp、vLLM 等）、前端 UI（Open WebUI 等）及辅助服务（SearXNG 搜索、Speaches 语音、ComfyUI 图像生成）预接线互联。支持 `harbor launch` 将本地 OpenAI 兼容后端接入宿主机编码工具，Boost 模块串联代理化工作流，`harbor eject` 可导出独立 docker-compose 文件。定位为本地开发环境助手而非部署方案。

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

- 一条 `harbor up` 命令编排 Docker Compose 并完成跨服务连接配置
- 汇集数百个服务：后端、UI、搜索、语音、图像生成、RAG、MCP 管理、工作流
- `harbor launch` 将宿主机编码工具接入 Harbor OpenAI 兼容后端
- `harbor eject` 导出独立 docker-compose 文件

## 适用场景

- 在本地一键拉起 Open WebUI 加推理后端的完整环境
- 给编码 CLI 指定本地后端模型而不用手改各家配置
- 探索和组合搜索、语音、图像生成等本地 AI 服务
- 配置试验后导出为独立 Docker Compose 自行维护

## 场景标签

 · 领域:LLM 基础设施/本地部署编排

## 证据(README 行号)

> L28: Harbor is a CLI and companion app that lets you spin up a complete local LLM stack—backends like Ollama, llama.cpp,
> L292: - Harbor is not designed as a deployment solution, but rather as a helper for the local LLM development environmen

## 星数曲线

```mermaid
xychart-beta
    title "av/harbor 星数(近 20 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 3262 --> 3295
    line [3264, 3267, 3270, 3273, 3277, 3279, 3280, 3279, 3278, 3277, 3281, 3282, 3284, 3285, 3287, 3288, 3290, 3291, 3293, 3293]
```

2026-11-08 3,264 → 2026-12-08 3,293（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `693e36b5b46b` · [字段定义](../../DATASET.md)*
