# Fast-Editor/Lynkr

⭐ 647 · JavaScript · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/Fast-Editor/Lynkr) · [官网](http://lynkrhq.com/) · 组织维护

**为 Claude Code 等 AI 编码工具做分层路由与 token 优化的 LLM 网关**

基于 Node.js 的 CLI 工具，以 HTTP 代理形式接入 Claude Code、Cursor、Codex 等编码工具，把请求按 SIMPLE/MEDIUM/COMPLEX/REASONING 四层路由到不同模型；提供 TOON/RTK 工具结果压缩、语义缓存、kNN+bandit 路由学习、会话粘滞与自动升级机制。支持 4 个本地与 14+ 云端模型提供商，通过改 base URL 即可接入（零代码改动）。附带交互式配置向导、基准脚本与排错指南。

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

- 按请求难度四层路由，简单请求走免费/廉价模型
- TOON/RTK 压缩与语义缓存，宣称大幅减少 token 用量
- 支持 Ollama、llama.cpp 等 4 个本地提供商离线运行
- SSE 流式传输，含跨格式（OpenAI→Anthropic）转换

## 适用场景

- 让 Claude Code/Cursor 把简单任务路由到本地 Ollama 以节省订阅额度
- 统一管理多个云端模型提供商并在其间自动回退
- 压缩大型 JSON 工具输出以降低 API 账单

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: ### An LLM Gateway which optimises your token usage.
> L180: ## Supported Providers
> L227: Lynkr analyzes each request and routes it to the appropriate tier. Simple questions use fast models. Complex refac

## 星数曲线

```mermaid
xychart-beta
    title "Fast-Editor/Lynkr 星数(近 11 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-20", "2026-11-23", "2026-11-26", "2026-11-27", "2026-12-03", "2026-12-07", "2026-12-12", "2026-12-15", "2026-12-16"]
    y-axis "stars" 639 --> 648
    line [640, 641, 642, 643, 641, 642, 643, 644, 645, 646, 647]
```

2026-11-17 640 → 2026-12-16 647（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `f3856349ebdb` · [字段定义](../../DATASET.md)*
