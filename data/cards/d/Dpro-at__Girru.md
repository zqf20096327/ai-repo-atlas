# Dpro-at/Girru

⭐ 2,132 · TypeScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/Dpro-at/Girru) · [官网](https://girru.dev) · 组织维护

**给个人与团队的本地优先 AI Agent 工作区/桌面应用**

开源跨平台（macOS/Windows/Linux，Android/iOS 在路线图）工作区，将 AI agent、项目、工具与多台计算机组织到一处：可创建带专长、性格、工具与偏好模型的 agent，按部门分工协作，通过共享项目记忆保持上下文，经本地协调 agent 委派任务。接入 OpenAI、Anthropic、Google 及 Ollama 等本地运行时，也可经现有订阅连接 Claude Code、Codex、Google Antigravity。附带 Girru Store 扩展生态与加密的 Vault 密钥管理；移动端相关功能部分标注为下次发布、尚未上线。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多 agent 分部门协作，含共享项目记忆与权限控制
- 本地记忆检索：qwen3-embedding:0.6b 模型，自报 100 万条记忆 36 ms 检索
- Girru Vault：AES-256-GCM 加密与 ML-KEM-768 等后量子共享，agent 可用 key 而不见明文
- 经订阅连接 Claude Code、Codex、Google Antigravity，无需单独 API key

## 适用场景

- 把多个 AI agent 组成团队协作推进项目并保留项目上下文
- 在本地硬件上运行本地模型处理任务
- 集中管理密码、API key、SSH key 并让 agent 安全调用
- 通过 Store 扩展 agent 的工具与系统集成

## 场景标签

`多智能体` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L19: Girru is an open-source workspace that brings your AI agents, projects, tools, and connected computers into one pla
> L21: **🧩 Girru Store** — Discover and contribute apps, extensions, MCP servers, skills, and specialties for your workspa
> L186: Use supported local models alongside connected providers such as OpenAI, Anthropic, and Google. Available connecti

## 星数曲线

```mermaid
xychart-beta
    title "Dpro-at/Girru 星数(近 21 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 0 --> 2330
    line [100, 107, 108, 110, 112, 113, 114, 115, 119, 120, 122, 124, 943, 1491, 1492, 1481, 1918, 2017, 2022, 2125, 2128]
```

2026-11-15 100 → 2026-12-14 2,128（+2,028）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `7b5a92bb6a3a` · [字段定义](../../DATASET.md)*
