# bottomless/agent-duel

⭐ 119 · TypeScript · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/bottomless/agent-duel) · [官网](https://agentduel.com) · 组织维护

**让开发者盲评编码 Agent 对战结果的桌面应用**

Electron 桌面应用：用户提交一个编码任务，系统随机抽取两个模型，各自在仓库副本上独立完成；用户在模型名公布前对比差异摘要、变更文件与预览并投票，被选中的结果回写到本地仓库。支持单 Agent 模式与免费推理，投票汇入公开排行榜。执行留在本机（本地 daemon 与 Arena 运行时），模型调用经官方云服务走 OpenRouter，或在 BYOK 构建中直接使用自己的 OpenRouter key；云服务闭源，历史记录以 SQLite 存于本地。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一 prompt 下两个模型并行作业，盲投票后揭晓模型身份
- 本地执行：本地 daemon + Arena 运行时，历史存 SQLite
- 投票汇入公开 leaderboard，提供 macOS/Windows/Linux 安装包
- 基于 Paseo 的 fork，战斗引擎基于 OpenCode 的 vendored fork

## 适用场景

- 对比两个模型解决同一编码任务的表现并择优保留
- 为编码 Agent 贡献盲测投票数据
- 在本地用自有 OpenRouter key 运行对战流程

## 场景标签

`模型评测` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  A desktop app for head-to-head coding agent battles, with single-agent mode and free inference. Pick the winning ag
> L55: See leaderboard for model performance

## 星数曲线

```mermaid
xychart-beta
    title "bottomless/agent-duel 星数(近 14 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2027-01-01", "2027-01-02"]
    y-axis "stars" 95 --> 121
    line [97, 100, 101, 102, 104, 105, 107, 112, 114, 115, 117, 118, 119, 119]
```

2026-12-04 97 → 2027-01-02 119（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `93fde0be388a` · [字段定义](../../DATASET.md)*
