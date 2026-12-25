# jamesarslan/local-agent-workbench

⭐ 3 · Python · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/jamesarslan/local-agent-workbench) · [官网](https://jamesarslan.github.io/local-agent-workbench/) · 个人维护

**按项目文件夹启动编程 agent 的桌面应用，自选模型运行位置**

Electron+Python 桌面应用（v0.6.1，MIT），让用户为每个项目文件夹选择模型运行位置（本机、SSH 远程 GPU 机、Ollama/LM Studio 服务器或托管 API）和使用的编程 agent CLI（OMP、Pi、Claude Code、Codex、Hermes、opencode），并把该选择与文件夹的指令、skills 和 MCP 工具一起保存。提供 run 摘要记录、基于明文 JSON 的可提交配置、doctor 环境检查与 workbench 命令行。不并行运行 agent、不审查 diff，无遥测与账号。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按项目文件夹保存 agent+模型来源组合，与 AGENTS.md/skills/MCP 配置绑定
- 模型可运行于本机、SSH 远程机器、Ollama/LM Studio 服务器或托管 API
- 运行记录生成 Markdown 摘要，可存为 profile 复跑旧任务
- 无遥测、无账号，密钥存于系统凭据库，不经命令行或项目文件传递

## 适用场景

- 为不同项目文件夹配置不同的模型与编程 agent
- 通过 SSH 在远程 GPU 机器上运行本地模型供 agent 使用
- 把 agent 环境配置以 JSON 文件形式提交到仓库共享

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Agent Workbench is a desktop app that lets you pick where a model runs (on this computer, on a GPU machine over SSH,
> L9: Workbench fits when you want a model and agent (OMP, Pi, Claude Code, Codex, Hermes or opencode) per project folder,

## 星数曲线

```mermaid
xychart-beta
    title "jamesarslan/local-agent-workbench 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-02 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `5cf3b35ae5dd` · [字段定义](../../DATASET.md)*
