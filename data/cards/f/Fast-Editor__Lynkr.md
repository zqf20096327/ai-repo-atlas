# Fast-Editor/Lynkr

⭐ 648 · JavaScript · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/Fast-Editor/Lynkr) · [官网](http://lynkrhq.com/) · 组织维护

**为 Claude Code 等 AI 编码工具做分层路由与压缩的 LLM 网关**

Lynkr 是一个本地 HTTP 代理网关，位于 Claude Code、Cursor、Codex 等 AI 编码工具与 LLM 后端之间，客户端仅需改一个 Base URL 环境变量即可接入。核心机制包括：按 SIMPLE/MEDIUM/COMPLEX/REASONING 四档自动分层路由（含 kNN 路由器与 bandit，夜间从自身流量再校准阈值）、内容指纹实现的会话粘性路由与自动升级、TOON/RTK 格式的大 JSON 工具输出压缩、语义缓存，以及全档位的 SSE 流式转发（原生直通与跨格式转换两种机制）。支持 4 个本地后端与 14+ 云后端，通过交互式向导或手写 .env 配置，npm 全局安装，Apache 2.0 许可。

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

- 四档分层路由：简单请求走免费/低价模型，复杂任务升级，会话粘性固定模型
- TOON/RTK 压缩与语义缓存（<300ms 命中、0 token 计费），宣称零代码改动接入
- 支持 4 个本地后端（Ollama/llama.cpp/LM Studio 等）与 14+ 云后端
- Wrap 模式可包裹 Claude、Copilot、Cursor 的 OAuth 订阅，仅在复杂任务上消耗订阅额度

## 适用场景

- 让 Claude Code/Cursor 的简单请求走本地 Ollama，订阅额度留给复杂任务
- 团队通过自有的 Databricks/Azure/Bedrock 基础设施统一路由 AI 编码流量
- 压缩 grep、文件读取、测试输出等大 JSON 工具结果以降低 token 消耗
- 完全离线的免费本地后端使用场景

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: ### An LLM Gateway which optimises your token usage.
> L167:                   Lynkr

## 星数曲线

```mermaid
xychart-beta
    title "Fast-Editor/Lynkr 星数(近 11 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-11-26", "2026-11-27", "2026-12-03", "2026-12-07", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20"]
    y-axis "stars" 640 --> 649
    line [642, 643, 641, 642, 643, 644, 645, 646, 647, 648, 648]
```

2026-11-21 642 → 2026-12-20 648（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `5300c500c3a2` · [字段定义](../../DATASET.md)*
