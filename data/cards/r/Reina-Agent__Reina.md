# Reina-Agent/Reina

⭐ 34 · AGPL-3.0 · 推送 2026-12-28 · [GitHub](https://github.com/Reina-Agent/Reina) · [官网](https://github.com/Reina-Agent/Reina/releases/latest) · 组织维护 · 中文 README

**本地优先的桌面/CLI AI Agent，管理编码任务与多智能体协作**

本仓库是 Reina 桌面 AI Agent 的发行渠道，仅提供安装包：macOS arm64 桌面应用与 macOS/Linux 独立 CLI。产品本体在本地运行，围绕工作区维护持久会话，支持并行子代理团队、自主目标（带 token/回合/时长预算）、插件与 MCP 接入；模型与 API key 由用户自备并存储于本地 ~/.reina/，无云端后端。桌面版带应用内自动更新；Windows 发行版已在 v0.0.35 后停止。许可证为 AGPL-3.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 并行多代理团队：git worktree 隔离、共享笔记、doneWhen 可验证完成检查
- 插件系统兼容 Claude Code 与 Codex 格式，支持 stdio/远程 MCP 服务器
- 同一引擎覆盖桌面、CLI 与 ACP 编辑器（如 Zed），共享 ~/.reina/ 配置
- 自带 --stateless/--trace-llm 支持基准评测与 RL rollout

## 适用场景

- 在本地代码仓库上运行持久化编码代理会话
- 将拆分到多个模块的任务分派给并行子代理
- 通过 daemon 在本地 7×24 无头运行自动化任务
- 为编辑器（Zed 等）接入 ACP 协议代理

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L17: **Reina** is a local-first AI agent for your desktop and terminal. It holds persistent, workspace-aware conversatio
> L25: - **Bring your own models** — Works with OpenAI (`openai-responses` / `openai-chat`), Anthropic (`anthropic-message

## 星数曲线

```mermaid
xychart-beta
    title "Reina-Agent/Reina 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-30", "2026-12-31"]
    y-axis "stars" 32 --> 35
    line [33, 34, 34]
```

2026-12-02 33 → 2026-12-31 34（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `5a754836b71b` · [字段定义](../../DATASET.md)*
