# geeks-accelerator/ollama-herd

⭐ 42 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/geeks-accelerator/ollama-herd) · [官网](https://ollamaherd.com) · 组织维护

**把自有 Mac/Linux/Windows 机器聚合成一个本地模型路由端点**

开源 AI 路由器：将用户已有的 Apple Silicon Mac、Linux 服务器与 Windows PC 组成机群，对外提供 OpenAI/Ollama/Anthropic 兼容的单一端点，路由 LLM、嵌入、图像生成、语音转写与视觉请求。核心机制包括 8 信号评分路由、mDNS 自动发现、模型回退、容量学习、57 项健康检查与实时仪表盘。以 Python 包提供两个 CLI 入口（herd 路由器、herd-node 节点代理），无需配置文件；Apple Silicon 上额外提供 MLX 后端、图像生成与语音转写。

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

- 8 信号评分路由（温度/内存/队列/延迟等）+ mDNS 零配置发现
- OpenAI/Ollama/Anthropic 兼容端点，Claude Code 与 Codex 可接入
- 五类模型路由：LLM、视觉、嵌入、图像生成（FLUX/SD3.5）、语音转写
- 57 项自动健康检查与按应用打标的用量分析

## 适用场景

- 在自有 Mac/Linux 机群上运行 Claude Code 和 Codex 等本地模型 CLI
- 让多个 Ollama 设备聚合成单一端点供 Open WebUI 等客户端使用
- 为团队应用按 tag 统计各应用的用量与延迟
- 跨多台机器做负载分配，避免所有请求排队在一台机器上

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L8: Ollama Herd is an open-source smart AI router that turns the machines you already own (Apple Silicon Macs, Linux ser
> L10: **Works with** Claude Code (Anthropic Messages API), Codex (OpenAI Responses API), Open WebUI, and any OpenAI- or O
> L225: - **`herd`** — FastAPI server with scoring, queues, streaming proxy, trace store, health engine, and dashboard

## 星数曲线

```mermaid
xychart-beta
    title "geeks-accelerator/ollama-herd 星数(近 9 点)"
    x-axis ["2026-11-29", "2026-12-02", "2026-12-09", "2026-12-12", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28"]
    y-axis "stars" 36 --> 44
    line [37, 38, 39, 40, 41, 42, 43, 42, 42]
```

2026-11-29 37 → 2026-12-28 42（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `d5bd2e22ea32` · [字段定义](../../DATASET.md)*
