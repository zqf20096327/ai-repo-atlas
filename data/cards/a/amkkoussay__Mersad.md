# amkkoussay/Mersad

⭐ 28 · Python · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/amkkoussay/Mersad) · 个人维护

**给多个 AI agent 提供共享记忆的 MCP 记忆服务器**

基于 MCP 协议的共享记忆服务器：多个 AI 客户端读写同一个本地 SQLite 文件，事实采用双时间轴模型（更新只失效不删除），决策作为带理由、证据、结局的一等单元存储，跨 agent 事实冲突进入队列由所有者裁决而非自动覆盖。写入路径不含 LLM，零 API key、零外部服务，附带本地实时图谱页面展示记忆网络。面向使用多个 agent 或客户端协作同一项目的用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双时间轴事实：更新失效不删除，可查询"当时是什么"
- 决策为一等单元，含理由、证据、被拒方案与 supersedes 链
- 跨 agent 冲突队列，仅由所有者裁决，机器不会静默覆盖
- 单 SQLite 文件零外部服务，写入路径无 LLM，可通过 Termux 跑在手机上

## 适用场景

- 多个 agent 协作同一项目时共享事实与决策
- 保留项目决策的完整理由与演变历史便于回溯
- 在无网络/无 API key 的本地环境维护 agent 记忆

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L70: MIRSAD is a **shared memory server for AI agents**, built on the
> L111: Install from PyPI: `pip install mirsad-mcp` — then point your MCP client

## 星数曲线

```mermaid
xychart-beta
    title "amkkoussay/Mersad 星数(近 7 点)"
    x-axis ["2026-11-22", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21"]
    y-axis "stars" 12 --> 29
    line [13, 16, 20, 21, 25, 27, 28]
```

2026-11-22 13 → 2026-12-21 28（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `a4c3a0ccd212` · [字段定义](../../DATASET.md)*
