# dynobox/dynobox

⭐ 13 · TypeScript · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/dynobox/dynobox) · [官网](https://dynobox.xyz) · 组织维护

**面向 coding agent 技能与工作流的确定性测试运行器**

开源 CLI 测试框架，把 agent 场景（提示、fixture、验收标准）写成 TS/JS/YAML 格式的 dyno 文件，在全新临时工作目录中运行 Claude Code、Codex、OpenCode、Pi、Cursor CLI、Antigravity CLI 等被测 harness，捕获工具调用、命令、文件、HTTP 请求与最终回答作为证据，用确定性断言（tool.called、artifact.contains 等）判定通过与否，支持多 harness 并行与重复迭代统计通过率。本地运行无需账号，可经 --save-run 上传运行摘要到仪表盘。为 1.0 前的 early-access 软件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 确定性断言体系覆盖工具调用、命令、文件、HTTP、transcript 与最终回答，不依赖模型评判模型
- 同一场景可跨 Claude Code/Codex/OpenCode/Pi/Cursor CLI/Antigravity CLI 多 harness 运行对比
- 临时工作目录隔离、可重复迭代并以 .FF.. 形式输出通过率定位 flaky 行为
- 提供实验性 CLI mocks 与 HTTP MCP 工具 fixture

## 适用场景

- 为团队自研的 agent skills 编写回归测试
- 对比同一任务在不同 coding agent harness 下的行为差异
- 重复运行场景以发现不稳定的 agent 行为并保留失败证据

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L12: Open-source test runner for coding agents and skills: run real workflows,
> L26: - Run the same scenario through Claude Code, OpenAI Codex, OpenCode, Pi, Cursor
> L157: Dynobox is closer to unit testing than model-graded evals. It evaluates captured

## 星数曲线

```mermaid
xychart-beta
    title "dynobox/dynobox 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-09", "2026-12-31"]
    y-axis "stars" 11 --> 14
    line [12, 13, 13]
```

2026-12-02 12 → 2026-12-31 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `53c65b9c178b` · [字段定义](../../DATASET.md)*
