# mateaix/mateone

⭐ 18 · TypeScript · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/mateaix/mateone) · [官网](https://one.mate.vip) · 组织维护 · 中文 README

**本地优先的 AI 编码工作台：统一驱动多个编码 CLI 并比较模型**

用 Rust + Tauri 构建的桌面工作台，通过内置桥接代理驱动最多 30 个本地编码 CLI（16 个支持 ACP 热池），可使用用户已有的订阅、API key 或本地 Ollama/LM Studio/Magpie，发送前清除密钥。提供 Arena 并排对比（含 Blind Mode、W-L-T 记录、共识辩论）、并行 Git worktree 的 Agent 团队、本地 diff 审查、可视化 Cron 工作流与审批。个人模式仅用 SQLite 无需 Java；团队模式可切换 Hybrid 或 Docker Compose 获得多租户 RBAC、IM 审批与费用管控。无遥测，Apache 2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 驱动 30 个编码 CLI（16 个 ACP 热池 + Codex App Server），自动读取 TOML/JSON/YAML 中的模型配置
- Arena 对比：Local vs Cloud / Model vs CLI / CLI vs CLI 预设、Blind Mode、W-L-T 记分板与 .md 导出
- Rust llm-bridge 在 OpenAI Chat ⇄ Responses ⇄ Anthropic ⇄ Gemini 间转换图像载荷
- Solo 零 Java SQLite 模式，可切换 Docker Compose 获得团队 RBAC 与审批流

## 适用场景

- 在同一个界面里运行和切换 Claude Code、Codex、Gemini CLI 等多个编码助手
- 用同一个提示对比不同模型或 CLI 的回答并盲评
- 在隔离的 Git worktree 中并行运行多个 agent 并人工审批合并补丁
- 团队场景下做 IM 审批、花费管控与用量统计

## 场景标签

`多智能体` `编码 Agent` `代码审查` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L9: **Run any coding CLI on any model—side by side, secret-safe, and fully self-hostable.**
> L11: Drive **30 local coding CLIs** (Claude Code, Codex, Gemini, Kimi, Aider, and more) with your existing subscriptions
> L27: |**30 Coding CLIs + Bridge Proxy**|Auto-detects 9 regional and 21 global CLIs (16 with ACP warm pools + Codex App S

## 星数曲线

```mermaid
xychart-beta
    title "mateaix/mateone 星数(近 9 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 19
    line [3, 7, 10, 11, 12, 14, 17, 18, 18]
```

2026-12-24 3 → 2027-01-02 18（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `3d4b0ea395d5` · [字段定义](../../DATASET.md)*
