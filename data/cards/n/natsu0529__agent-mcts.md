# natsu0529/agent-mcts

⭐ 20 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/natsu0529/agent-mcts) · [官网](https://pypi.org/project/agent-mcts/) · 个人维护

**在本地 GPU 上多次运行编码模型并按测试择优的 MCTS 工具**

对同一任务在多个 git worktree 中多次运行本地模型（或 Claude Code、Codex CLI），用项目测试加自动生成的测试为每次尝试打分，按蒙特卡洛树搜索（或 best-of-N）迭代修订并提交最优结果。提供浏览器 UI 展示搜索树、评分与 diff，也可纯终端运行；输出以 git squash 暂存、不自动提交。README 含多组基准测量，并声明局限：模型仅读取文本文件、适合小型仓库，测速时长在 Mac/小 GPU 上可达每尝试数分钟。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每次尝试运行在独立 git worktree，按测试得分择优后以 squash 暂存、不自动提交
- 浏览器 UI 实时展示尝试树、逐次得分、奖励与 diff，支持 --read-only 与启动 token 鉴权
- 同时驱动 Claude Code（--agent claude）与 Codex CLI（--agent codex）
- README 附多组 hidden tests 基准数据（Qwen3.5、qwen2.5-coder 等）

## 适用场景

- 用本地小模型在自有 GPU 上反复求解编码任务并自动择优
- 为 Claude Code / Codex CLI 的输出做测试驱动的多路搜索
- GPU 在远程主机时通过 SSH 端口转发在笔记本上查看搜索过程

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L23: It drives Claude Code the same way with `--agent claude` (measured with `haiku`), and Codex CLI with `--agent codex
> L25: > **Status: v1.0.** The whole loop (start a search, watch the tree, apply the answer) works from the browser or the
> L47: model = "qwen3.5-9b"         # agent = "local" is the default: llama.cpp, Ollama, vLLM, ...

## 星数曲线

```mermaid
xychart-beta
    title "natsu0529/agent-mcts 星数(近 6 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-13", "2026-12-14", "2026-12-28", "2026-12-29"]
    y-axis "stars" 15 --> 21
    line [16, 17, 18, 19, 20, 20]
```

2026-11-30 16 → 2026-12-29 20（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `e2efb844cf62` · [字段定义](../../DATASET.md)*
