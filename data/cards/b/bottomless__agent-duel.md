# bottomless/agent-duel

⭐ 90 · TypeScript · NOASSERTION · 推送 2026-11-28 · [GitHub](https://github.com/bottomless/agent-duel) · [官网](agentduel.com) · 组织维护

**让两个编码 Agent 同题对战、由用户投票选优的桌面应用**

Electron 桌面应用：用户提交一次编码任务，随机抽取两个模型在各自仓库副本中执行，随后查看差异摘要、变更文件并预览两个版本，在模型名未揭晓前投票保留其一或判平，胜出结果应用到本地仓库。执行全部在本地（本地 daemon 与 Arena 运行时），模型调用经官方云服务转发 OpenRouter，或 BYOK 构建直连；历史记录存于本地 SQLite。基于 Paseo 分叉，捆绑引擎源自 OpenCode 分叉，AGPL-3.0-or-later 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 盲测对战机制：投票前不揭晓模型名，消除标识偏差
- 两个 Agent 各自在仓库独立副本中执行，胜出结果直接合入
- 官方下载含推理服务，BYOK 构建可用自有 OpenRouter key 本地运行
- Arena 历史以 SQLite 存储在本地桌面端

## 适用场景

- 对同一编码任务对比两个模型的实现并选用更好的版本
- 为自己常用的编码模型积累人工投票评价
- 本地开发环境中用自己的 API key 运行 Agent 对战

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L52: See leaderboard for model performance
> L140: Agent Duel adds blinded coding-agent battles, side-by-side comparison, and voting that carries the selected result

## 星数曲线

```mermaid
xychart-beta
    title "bottomless/agent-duel 星数(近 21 点)"
    x-axis ["2026-10-27", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 17 --> 96
    line [23, 25, 28, 29, 30, 23, 34, 35, 43, 46, 52, 61, 65, 69, 70, 71, 74, 78, 87, 90, 90]
```

2026-10-27 23 → 2026-11-29 90（+67）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `43df7ecd0cad` · [字段定义](../../DATASET.md)*
