# Fast-Editor/Lynkr

⭐ 648 · JavaScript · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/Fast-Editor/Lynkr) · [官网](http://lynkrhq.com/) · 组织维护

**为 AI 编码工具做路由的 LLM 网关：压缩 token 并按层分发请求**

Lynkr 是一个 Node.js CLI 形式的 LLM 网关/HTTP 代理，位于 Claude Code、Cursor、Codex、Cline 等编码工具与 LLM 提供商之间。提供按任务复杂度的分层路由（SIMPLE/MEDIUM/COMPLEX/REASONING，kNN 路由器与 bandit 学习）、TOON/RTK JSON 工具结果压缩、语义缓存（<300ms 命中、0 token 计费）、粘性会话与自动升级、SSE 流式转换及策略限制。支持 4 个本地（Ollama、llama.cpp、LM Studio）与 14+ 云端提供商，通过改 Base URL 接入，零代码改动。npm 全局安装，`lynkr init` 交互式生成配置。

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

- 分层路由：简单任务发往本地免费模型，复杂任务升级到订阅/API 模型
- TOON/RTK 压缩大 JSON 工具输出，语义缓存命中不产生 token 计费
- 粘性会话指纹路由与守护式升级阶梯
- 支持 4 个本地提供商离线免费使用，14+ 云端提供商

## 适用场景

- 让 Cursor/Claude Code 的简单请求走本地 Ollama，节省订阅额度
- 公司通过自有 Databricks/Azure/Bedrock 基础设施路由编码工具流量
- 降低工具调用密集型会话的 token 消耗

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: ### An LLM Gateway which optimises your token usage.
> L165: Claude Code / Cursor / Codex / Cline / Continue
> L177: - ✅ Route through **your company's infrastructure** (Databricks, Azure, Bedrock)

## 星数曲线

```mermaid
xychart-beta
    title "Fast-Editor/Lynkr 星数(近 11 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-23", "2026-11-26", "2026-11-27", "2026-12-03", "2026-12-07", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-18"]
    y-axis "stars" 640 --> 649
    line [641, 642, 643, 641, 642, 643, 644, 645, 646, 647, 648]
```

2026-11-19 641 → 2026-12-18 648（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `308d9f99bb68` · [字段定义](../../DATASET.md)*
