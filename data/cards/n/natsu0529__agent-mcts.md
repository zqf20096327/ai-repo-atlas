# natsu0529/agent-mcts

⭐ 19 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/natsu0529/agent-mcts) · [官网](https://pypi.org/project/agent-mcts/) · 个人维护

**本地 GPU 上用 MCTS 多次运行编程模型并按测试选优的工具**

agent-mcts 在同一任务上多次运行本地 LLM（每次尝试在独立 git worktree 中进行），用用户测试加上模型自生成的测试对每次尝试打分，修订有希望的尝试，最终交付最优结果；支持树搜索与 best-of-N 两种策略，提供浏览器 UI 实时展示尝试树、得分与 diff，结果经 git merge --squash 暂存待人工审查。除本地模型外可驱动 Claude Code 与 Codex CLI。以 uv tool 安装，全程本地运行，无需 API key。README 注明基准仅覆盖单一模型家族与少量小任务。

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

- Monte Carlo Tree Search / best-of-N 多尝试并按测试打分选优
- 每次尝试在独立 git worktree 中进行，diff 经 squash 合并暂存、不自动提交
- 浏览器 UI 实时展示尝试树、得分曲线、token 数与 diff 对比
- 支持 llama.cpp / Ollama / vLLM 本地后端及 Claude Code、Codex CLI 驱动

## 适用场景

- 在能跑本地小模型的 GPU 上提升编程任务的通过率
- 对同一编码任务并行多种尝试并自动按测试择优
- 通过 SSH 端口转发在远程 GPU 机器上运行搜索并在笔记本查看

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: A small local model rarely gets a task right on its first try. agent-mcts runs it on the same task several times, ea
> L23: > **Status: v1.0.** The whole loop (start a search, watch the tree, apply the answer) works from the browser or the
> L45: model = "qwen3.5-9b"         # agent = "local" is the default: llama.cpp, Ollama, vLLM, ...

## 星数曲线

```mermaid
xychart-beta
    title "natsu0529/agent-mcts 星数(近 7 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-12-02", "2026-12-13", "2026-12-14", "2026-12-22"]
    y-axis "stars" 13 --> 20
    line [14, 15, 16, 17, 18, 19, 19]
```

2026-11-23 14 → 2026-12-22 19（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `ffda11c343f9` · [字段定义](../../DATASET.md)*
