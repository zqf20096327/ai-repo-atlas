# onyx-robotics/onyx-agent

⭐ 73 · TypeScript · Apache-2.0 · 推送 2026-11-20 · [GitHub](https://github.com/onyx-robotics/onyx-agent) · [官网](https://www.onyxresearch.ai/) · 组织维护

**组织级研究图谱 CLI：AI agent 团队自动在你的代码库上做实验**

Onyx 的本机部分：一个命令行工具加 SDK，让团队与 AI agent 在共享知识图谱上记录实验、数据、硬件、想法与因果。核心的 onyx research 在本机运行 autoresearch：基础 agent 研究仓库，变分算子提出假设，多个 worker 在各自 worktree 中通过项目端点（基准、仿真器、机器人）并行运行实验验证。运行依赖已登录的 Claude Code 或 Codex CLI 作为 agent 会话载体，需 git、登录凭证与仓库中的 research.json 配置。提供安装脚本与 npm 安装两种途径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- onyx research 并行 agent 流水线：base agent/var-op/worker 三种角色各自有技能文件
- 实验与结果通过组织任务队列运行，假设、结果与洞见写入知识图谱
- CLI 输出人读表格或 JSON/NDJSON，带 10 种退出码与幂等写入 SDK
- 安装脚本提供经 SHA256 校验的独立二进制（Linux/macOS/WSL，x64/arm64）

## 适用场景

- 让 agent 团队在代码库上自动跑实验并优化指标
- 团队把实验、数据与结论记入知识图谱并追溯来源
- 通过 onyx-site 把带硬件的机器接入研究端点

## 场景标签

`编码 Agent` `知识图谱` · 领域:编码与开发

## 证据(README 行号)

> L6: - **`onyx research`**: autoresearch on your machine. Agents run experiments on your codebase in parallel, and what t
> L83: Agents improve your code against your metrics: a base agent studies the repository, then a variational operator pro

## 星数曲线

```mermaid
xychart-beta
    title "onyx-robotics/onyx-agent 星数(近 8 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-14", "2026-11-29", "2026-11-30"]
    y-axis "stars" 68 --> 74
    line [69, 70, 71, 69, 71, 72, 73, 73]
```

2026-10-28 69 → 2026-11-30 73（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `bbcba77a8f61` · [字段定义](../../DATASET.md)*
