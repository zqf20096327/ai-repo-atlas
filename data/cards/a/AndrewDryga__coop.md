# AndrewDryga/coop

⭐ 100 · Go · MIT · 推送 2026-12-17 · [GitHub](https://github.com/AndrewDryga/coop) · [官网](http://coop.dryga.com/) · 个人维护

**在沙箱容器中安全运行编程 agent 并管理任务队列的工具**

co:op 用容器沙箱隔离编程 agent（Claude Code、Codex CLI、Antigravity CLI、Grok CLI）：仅挂载项目目录，隐藏 SSH 密钥、.env、云登录与 Git 凭据，默认过滤网络只允许 AI provider 与已批准域名。提供任务队列（coop loop 无人值守逐任务执行，每个任务用新 agent 避免上下文塞满）、fork 分支工作流（按 PR 方式审查合并）、多账号/模型切换与用量统计、Compose 项目服务管理、模型评测，以及 Zed/ACP 编辑器与 MCP 集成。以单个静态二进制分发，依赖 Docker 或 Apple Container。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 沙箱容器隔离：仅挂载项目、隐藏密钥、默认过滤网络出口
- 任务队列与无人值守 loop，每任务新建 agent 并做最终审查
- 多账号/模型 preset 团队配置，用量限制自动切换
- coop doctor 自检密钥隔离与网络限制，评测用独立 verifier 打分

## 适用场景

- 让编程 agent 通宵处理任务队列而不用担心密钥泄露
- 在 fork 中跑大型重构后再人工审查合并
- 用评测对比不同模型或 preset 在相同任务上的表现

## 场景标签

`编码 Agent` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L14: co:op runs the agent in a box: a container with your project mounted inside and nothing else of
> L3: Run Claude Code, Codex, Antigravity CLI and Grok in a sandbox where they can't read your secrets, API keys or other 

## 星数曲线

```mermaid
xychart-beta
    title "AndrewDryga/coop 星数(近 9 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-18"]
    y-axis "stars" 99 --> 115
    line [114, 108, 105, 104, 101, 102, 101, 100, 100]
```

2026-11-19 114 → 2026-12-18 100（-14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `c883facc768b` · [字段定义](../../DATASET.md)*
