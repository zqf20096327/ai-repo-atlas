# fatihacan1/dispatch-app

⭐ 7 · Rust · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/fatihacan1/dispatch-app) · [官网](https://dispatch.mehmetfatihacan.com) · 个人维护

**多编码 agent 编排桌面应用：boss agent 规划并调度多个 CLI**

用 Rust 编写的 Windows/Mac 原生桌面应用，用户写一句话后由 boss agent 拆解任务，在多个终端并行运行 Claude Code、Codex、Antigravity、OpenCode、Gemini、Copilot 与本地模型，并检查各 agent 的产出。机制包括：Markdown 格式的 agent 模板、可保存团队、任务审批（服务器命令默认先询问）、diff 可视化、BM25 本地检索的 boss 记忆、Tree-sitter 代码索引，以及通过 JSON 文件与 dispatch CLI 实现的 agent 间通信。不售卖 token，使用用户自己的各 CLI 账号订阅。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- boss agent 规划任务并调度多个真实 agent CLI 并行工作
- 同一团队内混用多个 provider，支持 OpenAI 兼容服务器（llama.cpp/LM Studio/Ollama）
- 每个 agent 模板按角色限定可用工具与连接的应用
- 本地记忆知识图谱、BM25 检索与 Tree-sitter 代码索引

## 适用场景

- 把一个开发任务拆给多个 coding agent 并行完成
- 在电脑和手机上审批 agent 提出的服务器命令
- 保存常用 agent 团队模板并一键启动

## 场景标签

`多智能体` `编码 Agent` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L3:  A team of coding agents, in one window.
> L16: - **Your own subscriptions.** Every agent is the real CLI, signed in with your account. Dispatch sells no tokens an

## 星数曲线

```mermaid
xychart-beta
    title "fatihacan1/dispatch-app 星数(近 3 点)"
    x-axis ["2026-12-28", "2027-01-01", "2027-01-02"]
    y-axis "stars" 5 --> 8
    line [6, 7, 7]
```

2026-12-28 6 → 2027-01-02 7（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `44ce3426f1de` · [字段定义](../../DATASET.md)*
