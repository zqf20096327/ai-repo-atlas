# huggingface/oppi

⭐ 449 · TypeScript · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/huggingface/oppi) · 组织维护

**基于 Hugging Face 排行榜结论优化的 Pi agent 变体**

oppi 在 Pi 1.2.0 之上添加一个扩展（extension/oppi.ts），替换 Pi 的四个工具与系统提示，每项改动均来自 Harness Leaderboard 轨迹中的发现：如超时改为对进程组发 SIGINT 而非整体 SIGKILL、bash 增加 300 秒默认超时、输出保留 1/3 头部与 2/3 尾部截断、编辑后返回 diff 而非仅成功消息等。模型、压缩、推理回放、会话与 JSON 输出沿用 Pi，按排行榜同一 lockfile 安装。可通过 pi -e 一次性运行，或以 Pi 包形式本地安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于排行榜轨迹发现的工具与提示替换（扩展文件仅一个）
- bash 默认 300 秒超时（OPPI_BASH_TIMEOUT 可调），超时进程组处理策略改进
- 输出截断保留 1/3 头部与 2/3 尾部，并给出 grep/sed 取回提示
- 支持一次性运行（pi -e）、项目本地安装或 git/npm 源加载

## 适用场景

- 在 Pi 上以排行榜验证过的配置运行编码 agent 任务
- 研究 harness 层改动对 agent 任务成功率与成本的影响
- 为现有 Pi 安装加载一个优化后的工具/提示扩展

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: oppi is Pi 1.2.0 plus one Pi extension (`extension/oppi.ts`). The extension
> L8: replaces Pi's four tools and its system prompt. Each change comes from a finding in the Harness Leaderboard
> L12: already among the cheapest harnesses and replays reasoning, so oppi starts from it and changes only the tools

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/oppi 星数(近 11 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 119 --> 479
    line [149, 178, 193, 219, 253, 286, 308, 330, 342, 364, 449]
```

2026-12-19 149 → 2026-12-31 449（+300）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `c29289c7930d` · [字段定义](../../DATASET.md)*
