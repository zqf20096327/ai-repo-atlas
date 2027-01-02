# huggingface/oppi

⭐ 489 · TypeScript · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/huggingface/oppi) · 组织维护

**Pi 编码 agent 的优化变体，源自 Harness Leaderboard 结论的 Pi 插件**

oppi 是 Pi 1.2.0 加一个扩展（extension/oppi.ts）：用同一 lockfile 按排行榜方式安装 Pi，然后替换其四个工具与系统提示词。每项改动对应 leaderboard 轨迹中的一项发现，如后台进程超时处理、bash 默认 300 秒超时、输出按 1/3 头 2/3 尾截断并保留 grep/sed 提示、进度条去重、编辑后返回带行号的 diff、参数别名与完整错误提示等。模型、压缩、推理回放、会话与 JSON 输出沿用 Pi；可作为独立可执行文件或 Pi 包加载，设置通过 OPPI_* 环境变量调整。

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

- 基于 leaderboard 轨迹的发现逐项替换 Pi 工具与提示词
- 后台任务超时改用 SIGINT 进程组策略，服务器进程可存活
- 输出截断保留头部 1/3 与尾部 2/3，并给出完整输出路径与 grep -n/sed -n 提示
- 以 Pi 包形式可通过 pi -e 或 pi install --local 加载

## 适用场景

- 在 leaderboard 同款环境下以改动后的工具与提示词运行 Pi agent
- 为已有 Pi 安装加载一套替代工具与提示词的扩展
- 复现或研究 harness 层面的排行榜改进点

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: oppi is Pi 1.2.0 plus one Pi extension (`extension/oppi.ts`). The extension
> L12: already among the cheapest harnesses and replays reasoning, so oppi starts from it and changes only the tools

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/oppi 星数(近 13 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 115 --> 523
    line [149, 178, 193, 219, 253, 286, 308, 330, 342, 364, 449, 489, 489]
```

2026-12-19 149 → 2027-01-02 489（+340）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `4f9cc610857c` · [字段定义](../../DATASET.md)*
