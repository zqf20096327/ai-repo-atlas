# huggingface/oppi

⭐ 342 · TypeScript · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/huggingface/oppi) · 组织维护

**基于 Pi 的 agent harness 变体，按排行榜轨迹调整工具与提示词**

oppi 是 Pi 1.2.0 加一个扩展（extension/oppi.ts）构成的 agent harness：扩展替换 Pi 的四个工具与系统提示词，每项改动来自 Harness Leaderboard 轨迹中的发现，如后台进程超时保留、默认 300 秒命令超时、输出截断保留头尾、进度条压缩、返回 diff 等。模型、compaction、reasoning replay、会话与 JSON 输出沿用 Pi。Pi 按排行榜同一 lockfile 安装；可独立运行，也可作为 Pi 包加载到既有安装。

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

- 改动均有排行榜轨迹依据并附对比表
- 默认 300 秒 bash 超时，超时结果说明如何获取更多时间
- 输出截断保留 1/3 头部与 2/3 尾部，并给出 grep/sed 提示
- 可作 Pi 包通过 -e、--local 或 npm 安装加载

## 适用场景

- 在 Pi 上以调整后的工具与提示词运行 agent 任务
- 参考排行榜轨迹中的改动依据复现 harness 行为
- 在既有 Pi 安装中以扩展形式加载该配置

## 场景标签

`提示工程` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L5: oppi is Pi 1.2.0 plus one Pi extension (`extension/oppi.ts`). The extension
> L6: replaces Pi's four tools and its system prompt. Each change comes from a finding in the Harness Leaderboard
> L10: already among the cheapest harnesses and replays reasoning, so oppi starts from it and changes only the tools

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/oppi 星数(近 8 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 131 --> 348
    line [149, 178, 193, 219, 253, 286, 308, 330]
```

2026-12-19 149 → 2026-12-26 330（+181）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `1c574ac80c7d` · [字段定义](../../DATASET.md)*
