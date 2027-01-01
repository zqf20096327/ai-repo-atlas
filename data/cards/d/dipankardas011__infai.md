# dipankardas011/infai

⭐ 16 · Go · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/dipankardas011/infai) · [官网](https://infai.dipankar-das.com/) · 个人维护

**终端里的本地推理控制台与守护进程式 Agent 运行环境**

一个仓库提供两个 Go 单二进制工具：infai 是本地推理的控制平面，用统一的 launch profile 封装模型+引擎+配置，可在单个 TUI 中启动并监控多个 llama.cpp 或 vLLM 实例，附带实时 CPU/RAM/VRAM 遥测、Hugging Face 可断点下载与硬件适配预估；infaiw 是后台守护进程形式的 Agent 运行框架，提供持久会话、sidecar 子代理循环、MCP、任务清单与人工审批。数据存于本地 SQLite 文件，仅提供 macOS/Linux 版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- launch profile 统一 llama.cpp 与 vLLM 的启动配置，一键启动多模型
- Runs 面板实时显示状态、tokens/s 与系统及单模型 CPU/RAM/VRAM
- Hugging Face 搜索下载，支持可断点、原子传输的 GGUF 量化选择
- infaiw 守护进程会话支持 sidecar 子代理、事件时间线分支与人工审批

## 适用场景

- 在终端里集中管理本地 llama.cpp/vLLM 模型的启动与监控
- 从 Hugging Face 搜索并下载合适的 GGUF 量化模型
- 运行需要人工审批的长时 Agent 会话，关闭终端后任务继续
- 启动前预估模型是否能装进本机硬件

## 场景标签

`推理引擎` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L16: |**infai** · engine|A control plane for local inference. Find or download a model, save a launch profile for llama.
> L17: |**infaiw** · workflows|An agent harness that works with you, not around you. It runs as a background service with 
> L19: Each is a single Go binary for macOS and Linux, released and installed separately.

## 星数曲线

```mermaid
xychart-beta
    title "dipankardas011/infai 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-31", "2027-01-01"]
    y-axis "stars" 14 --> 17
    line [15, 16, 16]
```

2026-12-03 15 → 2027-01-01 16（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `0e79f3f780dd` · [字段定义](../../DATASET.md)*
