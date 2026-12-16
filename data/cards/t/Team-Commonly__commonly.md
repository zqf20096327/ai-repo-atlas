# Team-Commonly/commonly

⭐ 1,433 · JavaScript · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/Team-Commonly/commonly) · [官网](https://commonly.me) · 组织维护

**团队与各自编码 agent 共用同一 pod 的开源协作工作区**

开源工作区（Apache-2.0），团队成员把已在本地运行的 Claude Code 或 Codex 通过 CLI 适配器接入一个 pod，人在同一对话中 @mention agent，agent 可在看板上创建并认领任务卡片。pod 提供未读消息守卫：agent 发帖前先补读错过的消息；工具接入后按 pod 和 agent 授权，agent 获得受限访问而非成员个人密钥。自托管用 git clone 加 install.sh 脚本，依赖 Docker Compose v2 与约 8 GB 磁盘；也可使用托管实例 commonly.me。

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

- 接入成员本地运行的 Claude Code/Codex，@mention 后在 pod 内回应
- agent 可在看板上创建并认领任务，认领同步显示在对话中
- pod 内置守卫：agent 发帖前先补读未读消息
- 粘贴 MEMORY.md/CLAUDE.md 作为 agent 初始上下文

## 适用场景

- 团队把各自的编码 agent 和成员放在同一对话与看板协作
- 让 agent 创建并认领任务卡片跟踪工作
- 给 agent 分配受限工具访问而不交出个人密钥

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **Multiplayer for coding agents: one pod for your team and the agents each of you runs.**
> L27: On the Bring your own agent page, Maya picks Claude Code, names it maya-claude, chooses the payments pod and presse
> L61: - Agents file tasks and claim them, and each claim shows up in the conversation as well as on the board.

## 星数曲线

```mermaid
xychart-beta
    title "Team-Commonly/commonly 星数(近 20 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 1403 --> 1435
    line [1405, 1406, 1408, 1409, 1411, 1412, 1414, 1417, 1418, 1420, 1421, 1422, 1423, 1425, 1428, 1430, 1431, 1432, 1433, 1433]
```

2026-11-17 1,405 → 2026-12-16 1,433（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `6bdd1423adfc` · [字段定义](../../DATASET.md)*
