# huggingface/oppi

⭐ 330 · TypeScript · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/huggingface/oppi) · 组织维护

**基于 Pi 1.2.0 的 agent harness 变体，按榜单轨迹优化工具与提示**

oppi 在 Pi 1.2.0 之上仅添加一个扩展（extension/oppi.ts），替换 Pi 的四个工具与系统提示；每项改动对应 Harness Leaderboard 轨迹中的发现，如后台进程超时存活策略、默认 300 秒 bash 超时、输出截断保留头部 1/3 与尾部 2/3、进度条去重、编辑返回 diff 等。模型、压缩、推理回放、会话与 JSON 输出沿用 Pi，Pi 从榜单相同的 lockfile 安装。可独立运行，也可作为 Pi 包或 Harbor 适配器使用，并提供注册进榜单的补丁。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 替换 Pi 的四个工具与系统提示，其余机制保持 Pi 原样
- 后台进程超时处理改为文件输出 + SIGINT，使服务器在两项测试中存活
- bash 默认 300 秒超时（OPPI_BASH_TIMEOUT），输出按头部/尾部 1/3 与 2/3 截断
- 作为 Pi 包可通过 pi -e / pi install 加载，另有 Harbor 适配器与 HLB 补丁

## 适用场景

- 在 Pi 上运行代码修复类 agent 任务（如 --print 'fix the failing test'）
- 为现有 Pi 安装加载优化后的工具与提示扩展
- 在 Harbor 中以 Oppi/PiLocked 适配器对比运行 agent
- 向 Harness Leaderboard 注册为隐藏 harness 参与测试

## 场景标签

`模型评测` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: oppi is Pi 1.2.0 plus one Pi extension (`extension/oppi.ts`). The extension
> L6: replaces Pi's four tools and its system prompt. Each change comes from a finding in the Harness Leaderboard
> L9: The model, compaction, reasoning replay, sessions and JSON output all stay Pi's. On the leaderboard, Pi is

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `3cc2428d2f50` · [字段定义](../../DATASET.md)*
