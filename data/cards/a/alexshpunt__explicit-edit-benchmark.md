# alexshpunt/explicit-edit-benchmark

⭐ 39 · JavaScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/alexshpunt/explicit-edit-benchmark) · [官网](https://huggingface.co/spaces/alexshpunt/benchmark-explorer) · 个人维护

**以 226 个确定性文件编辑任务评测 coding agent 的基准**

开源基准：用 226 个确定性、字节级精确校验的文件编辑任务（替换、插入、删除、移动、Unicode 边界等）测量 coding agent 与 agent harness 的编辑准确性；任务刻意小而机械，聚焦模型、工具与 harness 的差异。另含 Multi-Agent 套件：25 个 agent 同时编辑同一生成文件，通过隔离/共享两次运行得出 Precision、Resilience、Integrity、Final 四项分数。运行需 Node.js 24+、Linux/WSL2、Bubblewrap、被测 agent CLI 与模型访问，结果可提交至 Hugging Face Dataset 与公共排行榜。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 226 个确定性任务，字节级精确校验，每任务唯一正确结果
- Multi-Agent 套件测量 25 个 agent 同时编辑同一文件时的抗干扰能力
- 为 Pi、Codex CLI、Claude Code、OpenCode 等约 10 个 CLI 提供现成适配器
- 本地与官方两种观测模式，结果经 Hugging Face Dataset 公开发布

## 适用场景

- 比较不同 coding agent 在文件编辑任务上的准确率
- 评估自己的 agent harness 在多 agent 并发编辑下的稳定性
- 为 harness 贡献适配器并提交公共排行榜观测

## 场景标签

`模型评测` `编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L92: Explicit Edit (`explicit-edit`) is an open benchmark for measuring how accurately
> L93: coding agents and agent harnesses edit files across **226 deterministic,
> L112: Run either suite with your own model and harness, then share the observation.

## 星数曲线

```mermaid
xychart-beta
    title "alexshpunt/explicit-edit-benchmark 星数(近 4 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-27", "2026-12-09"]
    y-axis "stars" 37 --> 40
    line [39, 38, 39, 39]
```

2026-11-10 39 → 2026-12-09 39（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `032bab55be94` · [字段定义](../../DATASET.md)*
