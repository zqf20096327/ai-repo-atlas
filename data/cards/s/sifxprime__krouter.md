# sifxprime/krouter

⭐ 37 · JavaScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/sifxprime/krouter) · [官网](https://krouter.kodelyth.com) · 组织维护

**本地 AI 网关：为 AI 编码工具统一接入 95+ 供应商并节省 token**

以 npm 包或 Docker 镜像形式自托管的路由网关，将 Claude Code、Cursor、Codex、Cline 等客户端接入 95+ 供应商与 100+ 模型的单一本地端点。机制包括：RTK 工具输出压缩（默认开启）、Zenith 按成功率/延迟/配额评分选账号、多账号轮换、OAuth 自动刷新、跨供应商 fallback 组合，以及可选的 Presidio 本地 PII 脱敏（默认关闭，需 Docker 或 Python sidecar）。要求 Node.js 20.9+。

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

- RTK 压缩工具输出，README 称节省 20–40% 输入 token
- Zenith 路由按成功率、延迟与剩余配额评分账号
- 多账号轮换与跨供应商 fallback 组合
- 格式转换覆盖 OpenAI/Anthropic/Gemini/Cursor/Kiro/Vertex

## 适用场景

- 用订阅账号给 Claude Code/Codex 等 CLI 工具做统一接入
- 某供应商限流或故障时自动切换到其他账号或模型
- 发送请求前本地脱敏个人数据

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7:  Connect Claude Code, Cursor, Antigravity, Kiro, Copilot, Codex, OpenCode, Cline, OpenClaw, and any OpenAI-compatibl
> L111: - **RTK Token Saver** — on by default; compresses tool outputs to save 20–40% of input tokens per request

## 星数曲线

```mermaid
xychart-beta
    title "sifxprime/krouter 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-23"]
    y-axis "stars" 33 --> 38
    line [34, 35, 36, 37, 37]
```

2026-11-24 34 → 2026-12-23 37（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `48976caa1a5d` · [字段定义](../../DATASET.md)*
